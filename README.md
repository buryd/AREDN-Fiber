# AREDN-Fiber

Notes on using **hospital and EOC fiber** as a backbone for **AREDN** (Amateur Radio Emergency Data Network) mesh services.

Fiber is only the glass. AREDN is IP. If you turn a spare pair into Ethernet, the mesh can ride it **without the internet**.

## Full notes

See **[AREDN -Fiber.md](AREDN%20-Fiber.md)** for the complete write-up, including:

- Whether hospitals have dark fiber for emergency Ethernet
- Site checklist (campus LAN vs cut-resistant path vs hospital-to-EOC)
- Why fiber does not require internet
- How AREDN DtD (VLAN 2) and xlink work over fiber
- EOC / 911 / hospital spare-pair likelihood
- Site profile: **Emory Hospital Warner Robins**, Houston County, GA
- How to interconnect an **existing tunneled AREDN mesh** with fiber (fiber primary, WireGuard backup)

## Short version

| Path | Needs internet? | Use |
|---|---|---|
| Dark / spare fiber + DtD (VLAN 2) | No | Best hospital or hospital↔EOC backbone |
| Xlink on private Ethernet | No | When the switch will not pass VLAN 2 |
| WireGuard tunnel on fiber internet | Yes | Backup only; dies with the ISP |

Roof RF still reaches field nodes. Fiber stitches buildings and hubs.

## Houston County (working example)

- **Emory Hospital Warner Robins** (former Houston Medical Center), 1601 Watson Blvd
- **Houston County 911**, 200 Carl Vinson Pkwy, Warner Robins
- **Houston County EMA / EOC**, 102 Chief Williams Dr, Kathleen

Campus fiber and RF at the hospital are the first win. A spare pair to the Kathleen EOC is **not** assumed until City / County / Emory produce a strand map. Warner Robins municipal fiber on Watson Blvd is the most likely place that pair would exist.

## License

Planning notes for amateur radio emergency communications. Not a design spec and not authorization to use anyone else’s fiber.
