Authors : Lucas Schenkel and Kylian Mostin-Vanderplanck  
Use of AI : no  
Date : 21/11/26  

# 1. LibreNMS-server deployement

## Proxmox container setup
We first created a container in proxmox in Hyps2601 node

| Parameter  | Value|
| ------------- | ------------- |
| IP address  | 10.26.0.55  |
|  DNS | 10.26.0.254 |
|  Gateway | 10.26.0.254 |
|  Network | vmNet, vlan tag 260 |

## 2. SNMPv3 Configuration on Proxmox Nodes
 
SNMPv3 is configured in **`authPriv`** mode, which provides both authentication (**SHA**) and encryption (**AES**) so monitoring traffic is never sent in plain text.
 
- **SNMP version:** v3 (UDP port `161`)
- **Username:** `librenms_user`
- **Security level:** `authPriv` (Auth: `SHA` / Priv: `AES`)
- **Passphrase:** `KylianLucas` *(lab passphrase)*
 
### Why we configured the user manually
 
Running `net-snmp-create-v3-user` on `hyps12601` returned a false positive (`Apparently at least one snmpd daemon is already running`) because the `librenms_snmptrapd` process runs inside LXC `105` on the same host. To bypass this cleanly, we configured the SNMPv3 user directly in the configuration files.
 
### Commands executed on both `hyps2601` and `hyps12601`
 
**1. Install the SNMP packages and stop `snmpd`**
 
```bash
apt install -y snmpd snmp libsnmp-dev
systemctl stop snmpd
```
 
**2. Create the SNMPv3 user in `/var/lib/snmp/snmpd.conf`**
 
```bash
echo 'createUser librenms_user SHA "KylianLucas" AES "KylianLucas"' >> /var/lib/snmp/snmpd.conf
```
 
*When `snmpd` starts, it automatically hashes/converts this line into an encrypted `usmUser` entry.*
 
**3. Allow network listening on UDP port 161 and grant read-only access**
 
```bash
sed -i 's/^agentaddress.*/agentaddress udp:161/' /etc/snmp/snmpd.conf
echo 'rouser librenms_user priv' >> /etc/snmp/snmpd.conf
```
 
Verification:
 
```bash
grep -E "agentaddress|rouser" /etc/snmp/snmpd.conf
```
 
**4. Enable and start `snmpd`**
 
```bash
systemctl enable --now snmpd
systemctl status snmpd --no-pager
```
 
**5. Local verification using the numeric OID**
 
Debian does not load MIB text files by default, so querying `sysDescr` by name fails (`Unknown Object Identifier`). Using its numeric OID (`.1.3.6.1.2.1.1.1.0`) works directly:
 
```bash
snmpwalk -v3 -l authPriv -u librenms_user -a SHA -A "KylianLucas" -x AES -X "KylianLucas" 127.0.0.1 .1.3.6.1.2.1.1.1.0
```
 
Expected output:
 
```text
iso.3.6.1.2.1.1.1.0 = STRING: "Linux hypsXXXX ..."
```
 
<img width="959" height="440" alt="Capture d&#39;écran 2026-12-22 184244" src="https://github.com/user-attachments/assets/2fc42f19-58c7-4782-b14a-1dfb30def88c" />
 
---
 
## 3. Inter-VLAN Routing Fix (pfSense & Proxmox)
 
When testing connectivity from LibreNMS (`10.26.0.55`) to the Proxmox nodes (`172.31.80.26` and `172.31.80.126`), pings and `snmpwalk` initially timed out (100% packet loss), even though:
 
- `10.26.0.254` (gateway), `172.31.80.226` (pfSense LAN) and `8.8.8.8` were reachable with 0% packet loss.
- pfSense LAN and OPT2 firewall rules already allowed `IPv4 *` traffic.
 
**Root cause:** pfSense's automatic Outbound NAT only applies to the WAN interface. Therefore, packets from `10.26.0.55` reached the Proxmox hosts with their original source IP, and the Proxmox hosts did not know to route replies back through pfSense (`172.31.80.226`).
 
**Fix:** added the return route on both `hyps2601` and `hyps12601`:
 
```bash
ip route add 10.26.0.0/24 via 172.31.80.226
```
 
### Verification from the LibreNMS container (`105`)
 
```bash
ping -c 2 172.31.80.26
ping -c 2 172.31.80.126
docker exec -it librenms snmpwalk -v3 -l authPriv -u librenms_user -a SHA -A "KylianLucas" -x AES -X "KylianLucas" 172.31.80.26 .1.3.6.1.2.1.1.1.0
docker exec -it librenms snmpwalk -v3 -l authPriv -u librenms_user -a SHA -A "KylianLucas" -x AES -X "KylianLucas" 172.31.80.126 .1.3.6.1.2.1.1.1.0
```
 
Both pings returned 0% packet loss and both `snmpwalk` queries returned the `SNMPv2-MIB::sysDescr.0` string for each Proxmox node.
 
<img width="959" height="427" alt="Capture d&#39;écran 2026-12-22 190030" src="https://github.com/user-attachments/assets/543b1135-2a3d-4618-9264-01f84734d90e" />
 
---
 
## 4. Adding the Nodes to LibreNMS
 
In the LibreNMS web UI (`http://10.26.0.55:8000`), navigate to **Devices > Add Device** and add both `172.31.80.26` (`hyps2601`) and `172.31.80.126` (`hyps12601`) with these settings:
 
| Setting | Value |
| :--- | :--- |
| **SNMP Version** | v3 (port `161`) |
| **Auth Level** | `authPriv` |
| **Auth User Name** | `librenms_user` |
| **Auth Password / Algorithm** | `KylianLucas` / `SHA` |
| **Crypto Password / Algorithm** | `KylianLucas` / `AES` |
 
---
 
## 5. Remaining Tasks
 
- [ ] Make the return route (`10.26.0.0/24 via 172.31.80.226`) persistent on both Proxmox nodes if needed after reboot.
- [ ] **Wireshark captures & analysis**
  - [ ] Capture and compare SNMPv2c (plain text community string) vs. SNMPv3 (`authPriv` encrypted payload).
  - [ ] Capture and analyze SNMP traps (UDP port `162`).
- [ ] **Personal SNMP theoretical synthesis**
  - [ ] Write the conceptual summary (versions, OID/MIB, architecture, security, traps).

 

