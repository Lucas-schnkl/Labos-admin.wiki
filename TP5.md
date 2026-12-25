Authors : Lucas Schenkel and Kylian Mostin-Vanderplanck  
Use of AI : gemini to correct spelling mistakes  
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

## 5. Wireshark
### snmpv3  
<img width="1268" height="245" alt="image" src="https://github.com/user-attachments/assets/d93ee7f3-a914-4d14-926a-e4c024ad3f53" />
<img width="955" height="708" alt="image" src="https://github.com/user-attachments/assets/81920295-7206-47ec-8827-84e406aa6fa3" />  

### snmpv2  
<img width="1167" height="202" alt="image" src="https://github.com/user-attachments/assets/149cfbc6-6729-402e-b5bb-7f3a75a446c8" />
<img width="730" height="520" alt="image" src="https://github.com/user-attachments/assets/9fc78674-fd02-4d6a-bacf-e3adea27df8a" />

We can see in the SNMPv2c screenshots that the exchanges are readable : community, asked OIDs and the answer from the system (1.3.6.1.2.1.1.1.0) travel through the network without protection.

In the SNMPv3 screenshots, it is not readable, instead we can only see 'encryptedPDU: privKey Unknown'. This proves that the packets are encrypted and that nothing can be read on the network.

## 6. SNMP Synthesis

### MIB
MIB (Management Information Base) is a database that defines the structure of network equipment information (variable definitions, types, and descriptions).

AnOID (Object Identifier) is the unique address of a variable in the MIB, written as a sequence of numbers separated by dots:
* `1.3.6.1.2.1.1.1.0` → `sysDescr` (system description)
* `1.3.6.1.2.1.1.3.0` → `sysUpTime` (uptime)

The monitoring server (LibreNMS) stores MIBs to translate OIDs into human-readable names.

### Authentication & Packet Capture Analysis
In SNMPv1/v2c, there is no real authentication: the only mechanism is the community string, shared between manager and agent and transmitted in clear text with every request.
* SNMPv2c capture: The `get-request` and `get-response` frames expose everything in plain text—including the community string, requested OIDs (`1.3.6.1.2.1.1.1.0`), and the returned system value.

In SNMPv3, security is enforced through USM (`authPriv`):
* SNMPv3 capture: After an initial discovery exchange (`report 1.3.6.1.6.3.15.1.1.4.0`), all subsequent frames appear as `encryptedPDU: privKey Unknown`. This confirms that traffic is fully encrypted and neither credentials nor monitored data can be read on the network.

### SNMPv3 Benefits
| Improvement | Description |
| :--- | :--- |
| Authentication | Named users with hashed passwords |
| Integrity | Signed requests to protect against MITM attacks |
| Encryption | Encrypted payload (`encryptedPDU`), unreadable if intercepted |

### Traps
An SNMP Trap is an asynchronous notification sent by the agent to the manager when an event occurs (interface down, critical error, etc.). Unlike polling, the agent initiates the communication (UDP port `162`) for instant alerting.