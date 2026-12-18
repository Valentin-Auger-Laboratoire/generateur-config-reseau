# Cisco and VyOS configuration generator

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/generateur-config/

## What the tool does
Web tool (plain HTML / CSS / JavaScript) that writes network device configurations from a description, **after checking the data**.

**Cisco site (router + switch)**
- **Router-on-a-stick** router: 802.1Q sub-interfaces, gateway = first address of each VLAN, WAN link.
- Per-VLAN **DHCP** (gateway address excluded, optional DNS).
- **OSPF**: VLANs and WAN link advertised, `passive-interface default` except on the WAN.
- **SSH v2** only on VTY lines (no Telnet).
- Access switch: VLANs, trunk to the router (allowed VLANs), access ports (`Fa0/1-10`, `Gi0/1`…), PortFast.
- Checks: hostnames, invalid, reserved (1002–1005) or duplicate VLANs, networks not starting at the network address, **overlapping addresses**, **ports assigned twice**, router ID, etc.

**VyOS firewall**
- Interfaces, per-zone rulesets (default action), rules (protocol, source, destination, ports), applied through the **forward filter** by inbound interface, **stateful** firewall, optional OSPF area 0. VyOS 1.4 / rolling syntax (`set firewall ipv4 name …`).
- **Rule analysis**:
  - rule **never reached** because an earlier rule already covers all its traffic (opposite action = shadowed rule, same action = useless rule);
  - **two rulesets on the same interface**: the second is never reached;
  - **unfiltered interface** (no inbound ruleset);
  - `accept` default action, accept-all rule, port without tcp/udp protocol.

**Built-in examples**: Paris site and firewall of the [teleradiology network PoC](https://github.com/Valentin-Auger-Laboratoire/poc-reseau-teleradiologie). The "Original appendix" example restores rule 40 from the report appendix: the tool flags it as a duplicate of rule 10 (same interface eth4), as documented in the PoC README.

**No password** is entered or generated: the configuration contains a `<MOT_DE_PASSE>` (password) placeholder to replace on the device.

## Files
| File | Purpose |
|---|---|
| `generateur.js` | Engine: checks, rule analysis, text generation (testable with Node) |
| `index.html` | User interface, French / English |
| `tests/test.js` | Engine tests |

## Run the tests
```bash
node tests/test.js
```

## Limitations
- The generated configurations **have not been applied to real equipment**: review them before use.
- One WAN link per router; no NAT, Cisco ACLs or VPN.
- The VyOS analysis compares rules pairwise (a rule shadowed by a **combination** of several rules is not detected).
