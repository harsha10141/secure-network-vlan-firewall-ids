# Secure Network Design: VLAN Segmentation, Firewall Policy and IDS Monitoring

Computer Networks PBL project, Geethanjali College of Engineering and Technology (III-I, CSE-Cyber Security).

**Team:** Saket Verma (24R11A6286), Harshavardhan (24R11A6278)  
**Guide:** Ms. N. Radhika

A small campus-style network split into four VLANs, with a default-deny firewall between them and a
Suricata IDS watching a mirrored copy of the traffic. This repo has the switch config, firewall rules,
IDS rules, setup scripts and test scripts, plus the report and slides.

## View it (web dashboard, no setup needed)

Open `index.html` in any browser (double-click it). It is a web dashboard for this project with six pages:

- **Dashboard:** live counters, a traffic chart, alerts by type, and buttons to simulate attacks (SYN port scan, guest probe, DMZ pivot).
- **Live Traffic:** every packet with its source, destination, service, ALLOWED or BLOCKED, and the rule that matched.
- **IDS Alerts:** the alerts the Suricata rules would raise.
- **Firewall Rules:** the rule table. Switch a rule off and watch traffic get blocked.
- **Topology:** the network diagram with moving packets and a "send a test packet" tool.
- **Verification:** runs the report's test cases and shows PASS or FAIL.

It runs entirely in the browser and simulates the design, so nothing is sent over a real network.

To get a public link on GitHub: open the repo, go to **Settings > Pages**, set **Source** to
"Deploy from a branch", choose branch `main` and folder `/ (root)`, then press **Save**. After a minute the page is
live at `https://YOUR_USERNAME.github.io/secure-network-vlan-firewall-ids/`.

## Design

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 10 | Users | 192.168.10.0/24 | Student and staff PCs |
| 20 | Servers | 192.168.20.0/24 | Internal apps and file servers |
| 30 | DMZ | 192.168.30.0/24 | Public web server (192.168.30.10) |
| 40 | Guest | 192.168.40.0/24 | Internet-only access |

The firewall is the .1 gateway on every subnet and does all inter-VLAN routing.

| Source | Destination | Action | Ports |
|--------|-------------|--------|-------|
| Users | Servers | Allow | 80, 443, 22 |
| Users | Internet | Allow | 80, 443, 53 |
| Servers | Internet | Allow | 80, 443 (updates) |
| Internet | DMZ web server | Allow | 80, 443 |
| Guest | Internet | Allow | 80, 443, 53 |
| DMZ | Servers | Deny | all |
| Guest | Users, Servers | Deny | all |
| Any | Any | Deny and log | default |

## Expected outcomes

- **Segmentation works.** Hosts in different VLANs cannot talk to each other except through the firewall,
  so a compromised Guest or DMZ host cannot reach the internal Users and Servers networks.
- **Only the listed flows pass.** Users can reach the internal web server and the Internet, Guests get Internet
  only, and the Internet can reach only the DMZ web server on ports 80 and 443.
- **Blocked traffic is logged.** Denied attempts (for example Guest to Servers) appear in the firewall log with
  the `FW-BLOCK` or `FW-DEFAULT-DENY` prefix.
- **Scans are detected.** A SYN scan from a Users host produces the alert "Possible SYN port scan" (sid 1000001)
  in `/var/log/suricata/eve.json`, even though the firewall blocks the probes, because the IDS sees the mirrored trunk.
- **Policy violations are visible.** Guest-to-internal and DMZ-to-Servers attempts raise alerts 1000002 and 1000003.
- **VLAN hopping is hardened.** The trunk uses an unused native VLAN (999), allows only VLANs 10 to 40, and has
  negotiation turned off, so double-tagged frames are not forwarded into another VLAN.
- **Not measured.** Detection accuracy, false-alarm rate and throughput were not measured in this project.

## Limitations and future work

The IDS only alerts (it does not block), rule thresholds need tuning per network, and encrypted traffic is not
inspected. Future work: 802.1X port authentication, a SIEM (Wazuh or ELK), IPS mode, Zero Trust access.

## Responsible use

The scan and tests here are for your own lab network only. Do not run them on networks you do not own or
have permission to test.

## License

MIT, see `LICENSE`.
