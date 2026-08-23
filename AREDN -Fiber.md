# AREDN - Fiber

Saved from chat: Dark Fiber Support  
Date: Sunday, August 23, 2026  
Topic: Hospital dark fiber, emergency Ethernet, AREDN mesh, Houston County / Emory Hospital Warner Robins

This file is a full record of the conversation.

---

## 1. Do hospitals have dark fiber for emergency Ethernet communications?

**Some hospitals do, but it is not a spare emergency Ethernet network sitting unused at every facility.** Whether it can support emergency Ethernet depends on which kind of fiber you mean, and whether it has a physically separate path.

### What hospitals typically have

There are three different situations, and they are not the same thing.

**1. Spare strands on the hospital campus (most common)**  
Modern hospitals usually pull far more fiber than they light: 12-, 24-, 48-, or 96-strand cables between the main telecom room and each floor/building. Unused strands in those cables are technically dark fiber. They can be patched, given optics or media converters, and run as dedicated Ethernet (1G or 10G).

That is useful for a **dedicated emergency VLAN or isolated Ethernet circuit inside the campus**. It is not a backup if the cable itself is cut. Spare strands in the same jacket fail together.

**2. Leased or owned metro dark fiber (large systems, not every hospital)**  
Some health systems lease or own unlit fiber between hospitals, clinics, and data centers. Documented examples include:

- University of Maryland Medical System, which used dark fiber to link urban and rural hospitals for imaging, coordination, and emergency response
- St. John’s Episcopal Hospital (Lightpath dark fiber)
- Baptist Health, Mount Sinai, and Saint Francis, which used dark fiber for disaster-recovery Ethernet, Fibre Channel, and voice

That **can** carry Ethernet-based emergency communications between sites, including EHR access, VoIP, radio backhaul, and hospital-to-hospital coordination.

**3. Nearby municipal or carrier dark fiber**  
Many cities have unused municipal, utility, or carrier fiber. Hospitals sometimes already sit on those networks (government I-Nets, public-safety rings). Availability is local: a downtown trauma center is much more likely to have it than a small rural hospital.

### Can it be used for Ethernet-based emergency communications?

**Yes, if it is already terminated, tested, and you put Ethernet gear on both ends.** Dark fiber does not care about protocol. A pair of transceivers or media converters makes it Ethernet.

Typical emergency uses:

- Isolated hospital emergency LAN (command, ED, security, radios)
- Hospital-to-hospital or hospital-to-EOC/911 private Ethernet
- Dedicated VoIP / nurse call / radio-over-IP when the public internet is congested or down
- Backup path for clinical systems during a carrier outage

It only works as a **true emergency backup** if:

- The path is physically diverse (different conduit, different street, different building entrance)
- Both ends have power (UPS and generator)
- The fiber is documented, tested, and someone knows how to light it
- It is not the same cable that already carries production traffic

Spare strands in the same duct do **not** protect against construction cuts, floods, or fire. That is why hospitals still plan FirstNet, satellite, and radio when fiber is severed.

### Practical takeaway

| Setting | Dark fiber likely? | Good for emergency Ethernet? |
|---|---|---|
| Large urban / multi-campus system | Often yes, campus plus metro | Yes, if a diverse path exists |
| Typical single hospital | Spare campus strands, maybe one lit WAN | Campus yes; off-site only if leased |
| Small / rural hospital | Often no unused metro fiber | Usually not without a new lease or build |

Hospitals often have **unused campus fiber strands**, and some systems already run **private dark-fiber Ethernet** for clinical and disaster-recovery traffic. That can be used for emergency Ethernet, but it is not a universal, ready-to-use public-safety network. You have to confirm the strands, the path diversity, the optics, and the power at that specific site.

---

## 2. Site checklist (how to tell if existing fiber can carry emergency Ethernet)

**Rule:** unused campus strands can carry a dedicated emergency Ethernet LAN. They only survive a cable cut if they take a second physical path.

An interactive checklist was also created as a Cursor canvas:

`C:\Users\dell\.cursor\projects\c-Users-dell-New-folder-4-Dark-Fiber-Support\canvases\hospital-dark-fiber-checklist.canvas.tsx`

Pick Isolated campus LAN, Survives a fiber cut, or Hospital to EOC / other site. Answer Yes / No / Unknown. Verdicts: Ready, Conditional, Incomplete, or Not ready.

### Walkthrough at one hospital

1. **Records** — Get the strand map from IT or the cabling vendor. You need unused fibers between the two rooms that matter (ED/command, MDF, security, radio room).
2. **Panels** — Confirm those strands land on a patch panel. Mid-span splices are not usable in an event.
3. **Path** — Same jacket or same conduit = isolated LAN only. Second riser, second entrance, second street = cut-resistant backup.
4. **Power** — Both rooms on UPS and generator. The emergency switch has to be on that power too.
5. **Optics** — Matching SFPs or media converters on the shelf. OM3/OM4 uses SR; OS2 uses LX/LR. Distance has to fit the optic.
6. **Runbook** — Named people who can patch it without a change ticket, then test it in a communications drill.

### Who to ask

| Role | What they can confirm |
|---|---|
| Hospital IT | Spare ports, SFP stock, WAN vs dark fiber, VLAN isolation |
| Facilities / plant ops | Conduit routes, dual entrance, UPS, generator, room access if badges fail |
| Cabling vendor | As-builts, OTDR, unused strand count |
| Carrier or municipal fiber | Lease/IRU to another hospital, EOC, or 911; restoration SLA |
| Emergency management | HICS use case and who is allowed to light it |

### Decision rule

- **Isolated campus Ethernet:** unused terminated strands + optics + protected power. Useful when the internet is down or you need a private command LAN.
- **Cut-resistant backup:** the pair must leave through a second entrance and a second street. Spare glass in the same duct dies with production.
- **Off-site (hospital to EOC or another hospital):** you need an actual dark-fiber lease, municipal strand, or Ethernet E-Line to a named far end. Most community and rural hospitals will fail this until they buy that circuit, or use microwave, FirstNet, or satellite.

Standards to confirm with the facility team before treating any path as operational:

- TIA-1179 healthcare cabling
- Joint Commission primary/secondary communications (EM.12.02.01 / related EM chapter)
- NFPA 99 essential electrical coverage

---

## 3. Does fiber require internet for communications to work?

**No.** Fiber is only the glass. Communications work as soon as both ends have power, optics, and a switch or media converter. The public internet is optional.

Fiber carries light between two points. Ethernet, voice, radio-over-IP, and storage can all run on that private path with no ISP involved. That is what dark fiber is for: you light it yourself and it becomes a private LAN or a private Ethernet circuit.

What actually has to be true:

- The strand is intact
- Both rooms have power (UPS / generator if this is emergency use)
- Matching transceivers or media converters
- Devices addressed so they can find each other (local IPs, not a public website)

What you do **not** need:

- An internet service provider
- DNS or cloud apps
- A public IP address

The confusion is “fiber internet.” That is fiber used as a pipe **to an ISP**. If the ISP or their core network is down, that service dies even though the glass is fine.

For hospital emergency Ethernet:

| Setup | Needs internet? | What still works if the internet is down |
|---|---|---|
| Dark fiber or campus fiber between two rooms/buildings | No | Private phones, radios, HICS laptops, local EHR if the servers are on that LAN |
| Fiber internet / DIA from a carrier | Yes | Usually nothing beyond that carrier’s network |
| Lit Ethernet E-Line (point-to-point, not internet) | No | Same as dark fiber: private site-to-site Ethernet |

Two hospital buildings on dark fiber can keep talking after the internet fails. They cannot reach cloud EHR, Gmail, or anything that only lives on the public internet unless those systems also sit on the private fiber path (local servers, a data center on the same ring, and so on).

That is why spare campus fiber is useful as an **isolated emergency LAN**, and why it is not a substitute for internet unless the applications you need are local.

---

## 4. Could fiber support AREDN mesh network services?

**Yes.** Fiber can carry AREDN mesh traffic and the services on it. It does not need the internet to do that.

AREDN is an IP mesh. RF is the usual last mile. Ethernet or fiber is a supported backbone. Nodes already know how to mesh over a wire using **Device-to-Device (DtD)** linking. OLSR treats that path as very cheap (link cost about 0.1), so MeshChat, VoIP, email, cameras, and file services prefer fiber over radio when both exist.

### How fiber fits AREDN

**1. Campus / hospital dark fiber (best match)**  
Put an AREDN node at each end of the fiber. Convert fiber to Ethernet, then DtD-link the nodes.

- AREDN DtD uses **VLAN 2** (802.1Q tagged)
- The fiber pair only has to pass that Ethernet, including VLAN tags
- No ISP, no DNS, no public internet
- Mesh services on each node’s LAN then work across buildings as one mesh

**2. If the hospital switch will not pass VLAN 2**  
Use an AREDN **cross-link (xlink)** over a dedicated Layer-2 Ethernet circuit, or run a **tunnel** across a private IP path. Same services; extra config. A dedicated dark pair is cleaner than sharing the hospital LAN.

**3. Fiber internet (different job)**  
AREDN **Supernodes** and internet tunnels *do* use the internet. Official AREDN guidance even prefers fiber for that because of bandwidth and latency. That links mesh islands worldwide. It is optional, and it fails when the internet fails. Dark-fiber DtD does not.

### What still works on fiber

Anything advertised as an AREDN service can ride the fiber backbone:

- MeshChat / Raven
- Analog or IP phones (Asterisk / PBX on a node LAN)
- Email, file drop, video, sensors
- Routing between 2.4 / 3.4 / 5.8 GHz roof nodes so they do not have to RF-mesh through each other

Typical hospital pattern: **fiber between buildings, RF off the roof** to other AREDN sites, EOC, or field nodes.

### What fiber does not replace

- Radios to places with no fiber
- A licensed amateur operator for the RF parts (ARES/RACES). The fiber hop is Ethernet, not a ham transmission; the antennas still are.
- Hospital production network. Keep AREDN on its own pair/VLAN. Do not trunk VLAN 2 across clinical switches unless IT explicitly allows it.

### Practical test

If two AREDN nodes, one at each end of a lit fiber pair, show each other as a **DtD neighbor**, the mesh and its services will work over that fiber with no internet. If they do not, the usual cause is a switch dropping VLAN 2 tags.

Hospital dark fiber is a strong AREDN backbone. Use it to stitch buildings and roof nodes together; keep RF for the last mile; keep internet tunnels as a bonus, not the emergency path.

---

## 5. Do EOCs and local hospitals have fiber pairs that could be used for emergency AREDN?

**Sometimes, not automatically.** Many EOCs sit on municipal or public-safety fiber that includes spare pairs. Local hospitals are on that same network in some counties and completely separate in others. If a spare pair actually runs between the two buildings, AREDN can use it as a private backbone with no internet.

### What is common

**EOCs, 911/PSAPs, and county complexes**  
These are usually on a government fiber ring (I-Net, public-safety network, utility fiber). Those cables are often 48-, 96-, or 144-strand. Production uses a few pairs. Spare pairs at the EOC are common, especially at “front line” sites that were built with diversity plus unused glass.

**Hospitals**  
They usually have fiber, but often **not the same fiber as the EOC**:

| Situation | Hospital–EOC spare pair likely? |
|---|---|
| County/municipal hospital, or hospital already on the city/county ring | Often yes |
| City/utility dark fiber that already serves both (examples: Blount County TN, Lakeland FL) | Yes, ask for an unused pair |
| Large private health system with its own metro fiber | Maybe to sister hospitals; usually **not** to the EOC |
| Typical community hospital with one commercial DIA circuit | Unlikely; you would have to lease or build a path |
| Rural hospital / rural EOC | Often no shared fiber; RF, microwave, or FirstNet is the realistic path |

Real examples of both sites on one network: Blount County’s MACNet puts government buildings, the 911 center, **and** Blount Memorial Hospital on the same fiber. Lakeland Electric leases dark fiber to Lakeland Regional Medical Center. Lucas County ARES and Lane County have already planned AREDN between hospitals and EOCs, including fiber where it exists.

### If a pair is available, AREDN can use it

That path does not need the internet. Treat it like hospital campus DtD:

- Light the pair with Ethernet (media converters or SFPs)
- Put an AREDN node at the EOC and one at the hospital
- Mesh them over **VLAN 2** (DtD) on that isolated pair
- MeshChat, VoIP, file drop, and other AREDN services then work between the two sites
- Roof RF at each end still reaches field nodes that have no fiber

Keep it off 911 production, hospital EHR, and county business VLANs. A spare pair or a dedicated VLAN that only those two AREDN nodes see is the workable model. The pair used for NG911 or CAD should stay untouched.

### What usually blocks it

- Both buildings have fiber, but **different owners** (hospital carrier vs county I-Net) with no splice between them
- Spare strands exist, but they are in the **same cable** as 911 or hospital WAN — a dig takes AREDN down with production
- IT/911 will not pass **VLAN 2** on their switches — dedicated dark pair or a media-converter island avoids that
- No written agreement: county CIO, 911 director, hospital IT, and ARES/RACES all have to allow it
- Amateur radio rules still apply to the **RF** parts; the fiber hop is Ethernet, but licensed operators still run the AREDN system

### How to find out for a given county

Ask three people, not one:

1. **County IT / 911 / EOC** — strand map, I-Net sites, unused pairs at the EOC demarc
2. **Hospital IT / plant ops** — whether they already land on municipal or utility fiber, and unused pairs in their entrance facility
3. **City/utility fiber or the ILEC** — whether a dark pair or Ethernet E-Line can be patched **from hospital MDF to EOC MDF**

Pass only if all of these are true: unused strands at both ends, a continuous path between those two rooms, VLAN 2 (or a cross-link) allowed, UPS/generator at both ends, and a written emcomm use agreement.

**Bottom line:** EOCs often have spare fiber; hospitals often have spare fiber; a spare pair **between** them exists mainly where both already sit on the same municipal or utility network. Where that pair exists, it is a strong AREDN backbone for emergency services. Where it does not, you still use RF mesh, microwave, or a new leased Ethernet circuit — do not assume the hospital’s internet fiber reaches the EOC.

---

## 6. Site profile: Emory Hospital Warner Robins, Houston County, GA

**Emory Hospital Warner Robins is a good AREDN hospital site. A spare fiber pair from that hospital to the Houston County EOC is not something you should assume exists today.**

The hospital is the former Houston Medical Center, now **Emory Hospital Warner Robins**, 237 beds, at **1601 Watson Blvd, Warner Robins, GA 31093**. Emory also owns **Emory Hospital Perry** (1120 Morningside Dr). Those are private Emory campuses, not city buildings. Houston Healthcare joined Emory Healthcare in June 2025.

### The three buildings that matter

| Site | Address | Role | Fiber you can reasonably expect |
|---|---|---|---|
| Emory Hospital Warner Robins | 1601 Watson Blvd | Trauma/ED, likely ARES radio already on site | Campus fiber plus commercial WAN (AT&T/Hargray-class). Spare **campus** strands likely. Spare pair **to the EOC** not documented. |
| Houston County 911 / Emergency Services | 200 Carl Vinson Pkwy, Warner Robins | PSAP / dispatch | On or being tied to **City of Warner Robins municipal fiber**. Spare pairs more plausible here. |
| Houston County EMA / EOC | 102 Chief Williams Dr, Kathleen | County EOC / fire HQ | County public-safety plant. ~10 miles from the hospital. Not the same building as 911. |

The hospital and City Hall sit on the **same Watson Blvd corridor** (City Hall is 700 Watson). Warner Robins already has about **28 miles of municipal fiber** to ~27 city facilities (A2D partnership / city WAN), and the county has been connecting CAD/911 onto that city fiber. That plant likely **passes near** the hospital. That is not the same as a lit drop, spare pair, or permission to use it for AREDN.

Emory’s ~$60M Epic cutover means a private path to Atlanta/Emory. That is **internet/WAN for clinical systems**, not an emergency mesh to Kathleen.

Ham radio already licensed at the hospital: **WM4B** 146.670 / 443.150 “Houston Medical Center.”

### Verdict for AREDN at this site

**On the hospital campus:** likely yes. Multi-building campus, ham repeaters already on site. Roof RF plus a DtD node in the radio room is the fastest win.

**Hospital ↔ 911 (Carl Vinson):** possible only after a strand survey. Same city, municipal fiber exists, maybe 3–6 miles. You still need an unused pair or an isolated Ethernet/VLAN, plus city + hospital IT approval. Do not ride the 911 CAD circuit.

**Hospital ↔ EOC (Kathleen):** unlikely to have a spare pair sitting unused. Different owner, different campus, about **10 miles**. Plan on RF, microwave, or a **new** dark-fiber / Ethernet E-Line lease.

**Warner Robins ↔ Perry hospitals:** Emory may already light a private WAN between campuses. That could carry AREDN **only** if Emory IT gives you a dedicated pair or isolated VLAN. Treat that as a later ask, not the emergency path.

### Practical AREDN design for Houston County

1. AREDN node at Emory WR (radio room / roof), DtD into campus spare fiber if you want building-to-building mesh.
2. RF from that roof toward 911 and the Kathleen EOC (line-of-sight is the first radio survey).
3. Second node at 200 Carl Vinson and third at 102 Chief Williams.
4. Ask City IT whether a **dark pair or emergency-only VLAN** can be patched 1601 Watson → 200 Carl Vinson **without** touching CAD.
5. If that fails, quote Hargray/AT&T for a private E-Line or dark pair. That still needs no internet once lit.

Georgia ARES already has a **hospital net** (HF/VHF/Winlink/D-STAR) and this facility has historically been in that world. AREDN would be an add-on, not a replacement.

### Who to ask

- **Hospital:** Emory WR IT, plant ops, emergency management (Kevin Splaine’s campus leadership / local EM). Confirm MDF location, unused strands, and the WM4B radio room.
- **County:** Houston County EMA, 102 Chief Williams, Kathleen — Director Christopher Stoner.
- **911:** Houston County Emergency Services, 200 Carl Vinson.
- **City fiber:** Warner Robins IT / Development (municipal WAN).
- **Hams:** WM4B trustee, Central GA ARC, Middle Georgia Radio Association, GA ARES Hospital Net.

**Bottom line for this county:** use this hospital as an AREDN **RF and campus-fiber** hub. Do not count on an existing unused pair from 1601 Watson Blvd to the Kathleen EOC until City/County/Emory produce a strand map. The municipal fiber on Watson Blvd is the most likely place that pair would exist if it exists at all.

---

## 7. Could an AREDN mesh network ride on fiber?

**Yes.** AREDN can ride on fiber. Fiber is only the glass. AREDN is IP. If you turn that fiber into Ethernet, the mesh will use it.

It does **not** need the internet.

### How it actually rides

AREDN already meshes over a wire. That is **DtD** (device-to-device). Nodes look for **VLAN 2** on Ethernet and treat that path as a very cheap mesh link. OLSR prefers it over radio.

Fiber just extends that Ethernet:

```
AREDN node  →  switch/SFP  →  fiber pair  →  SFP/switch  →  AREDN node
                 (VLAN 2)                         (VLAN 2)
```

Once those two nodes see each other as DtD neighbors, MeshChat, VoIP, file drop, and the rest of the mesh services work across the fiber the same way they work across RF — usually faster and more stably.

### Three ways to do it

| Method | Needs internet? | When to use |
|---|---|---|
| **DtD on a dark/spare pair** (VLAN 2) | No | Best. Hospital campus, or hospital↔EOC if a spare pair exists |
| **Cross-link (xlink)** on a private Ethernet circuit | No | When the switch will not pass VLAN 2 |
| **Tunnel / supernode** on fiber internet | Yes | Linking distant mesh islands. Dies if the ISP dies |

For emergency hospital–EOC use, use the first one. Do not put the emergency mesh on “fiber internet.”

### What has to be true

- A continuous fiber pair between the two rooms
- Optics or media converters at both ends
- Power (UPS/generator if this is emergency)
- VLAN 2 passed, **or** an xlink instead
- Isolated from hospital EHR, 911 CAD, and county business VLANs
- Licensed hams still operate the AREDN nodes (the fiber hop is Ethernet; the radios are still amateur radio)

### What it does not do

Fiber does not replace roof radios. It is the **backbone** between buildings. RF is still how you reach shelters, vehicles, and sites with no pair.

For Emory Warner Robins: campus fiber can carry AREDN between buildings on Watson Blvd. A municipal or leased pair could carry it to 911 or the Kathleen EOC **if** that pair is available and isolated. The mesh will ride that glass with no internet.

---

## 8. How would an established tunneled AREDN mesh be interconnected with fiber?

**Yes.** You do not rebuild the mesh. You add fiber as a second path between the same two (or more) tunnel endpoints. Routing then prefers the fiber. The tunnels stay up as the internet backup.

An established tunnel mesh already has AREDN nodes that reach each other over WireGuard on the WAN/internet. Fiber is just another neighbor interface on those same nodes: **DtD (VLAN 2)** on a spare pair, or an **xlink** across someone else’s Ethernet.

### Target topology

Keep what you have. Land fiber on the **tunnel nodes**, not on random LAN PCs.

```
Today (internet only)
  Hospital AREDN ◄──── WireGuard tunnel ────► EOC AREDN
       │ WAN/ISP                           WAN/ISP │

After interconnect (fiber primary, tunnel backup)
  Hospital AREDN ◄════ dark fiber / Ethernet ════► EOC AREDN
       │ DtD VLAN 2 or xlink              DtD/xlink │
       │                                            │
       └── still tunneled on WAN, higher cost ──────┘
  Roof RF at each site stays for field nodes
```

OLSR/Babel will pick the cheaper path. A DtD fiber hop is very cheap. A tunnel can be left more expensive so it is used only when the fiber dies.

### Which fiber method to use

| What you actually have | Use this | Why |
|---|---|---|
| Spare/dark pair you light yourselves, both ends AREDN | **DtD, VLAN 2** | Native mesh Ethernet. No internet. Best for hospital↔EOC. |
| Lit Ethernet already there (city I-Net, carrier E-Line) that will **not** pass VLAN 2 | **Xlink** | You pick another VLAN and a /31. Transport is a dumb pipe. |
| Only “fiber internet” (DIA) | Keep the **tunnel** | That is not a private path. It dies with the ISP. |

Do not convert the existing WireGuard session to “run over fiber internet” and call that the emergency backbone. That is still the internet.

### How to interconnect (do this in order)

**1. Pick the two tunnel endpoints**  
Use the hospital tunnel node and the EOC (or 911) tunnel node. Those already know the mesh. Adding fiber there stitches the whole tunneled island onto the glass.

**2. Build an isolated Ethernet between those two rooms**  
Spare pair + SFPs/media converters, or a dedicated VLAN on municipal fiber. Do not share hospital Epic, 911 CAD, or county business VLANs.

**3. Plug into the DtD/xlink port, not the WAN port**  
WAN stays for the tunnel (ISP). DtD is usually VLAN 2 (hAP port 5 on many nodes). If the middle network cannot tag VLAN 2, configure an **xlink** on an unused VLAN (example: VLAN 20, `172.16.1.0/31`) on a spare Ethernet port.

**4. Confirm a new neighbor**  
On each node you should see the far end as **DtD** or **xlink**, while the old tunnel neighbor is still listed. Mesh services should keep working; they just gain a second route.

**5. Make fiber primary, tunnel backup**  
Raise the **tunnel cost/weight** on those two nodes (many groups use 3 or higher) so the mesh prefers fiber. Leave the tunnels **enabled**. Prove failover: unplug the fiber, traffic should move to the tunnel; plug it back, traffic should return to fiber.

**6. Do not turn tunnels off** until that test is written into the EOC/hospital comms drill.

### Rules that keep a live tunnel mesh from breaking

- **One fiber path between two hubs is enough** at first. Other tunneled sites can keep tunneling into the hospital or EOC hub. You are not required to fiber every peer.
- **Do not put tunnel WAN and DtD on the same VLAN.** WAN = internet. DtD/xlink = private glass.
- **Avoid loops of equal cost.** Two cheap paths (fiber DtD + cheap tunnel) between the same sites will flap. Fiber cheap, tunnel expensive.
- **Do not let tunnels ride the mesh.** AREDN already tries to stop this. If WAN dies, the tunnel must not recurse over RF/fiber back to itself.
- **Keep RF.** Fiber is the backbone. Field nodes still mesh by radio to the hospital/EOC roofs.

### What “interconnected” looks like in Houston County

- Existing AREDN tunnel cloud stays as-is.
- Emory Warner Robins tunnel node and Houston County EOC (or 911) tunnel node get a private Ethernet over fiber.
- DtD or xlink comes up; MeshChat/VoIP follow the fiber.
- If the pair is cut or the city switch dies, WireGuard over ISP (or FirstNet) takes over until the glass is back.

**Short version:** interconnect at the tunnel endpoints, add DtD or xlink on isolated fiber, leave WireGuard up at a higher cost. The established mesh does not get rebuilt; it gains a non-internet backbone.

---

## Key technical notes (AREDN)

- **DtD:** Device-to-Device Ethernet linking. VLAN 2. Native AREDN mesh over a wire or fiber-converted Ethernet.
- **Xlink:** Cross-link for non-AREDN Layer-2 paths (other radios, carrier Ethernet, switches that will not pass VLAN 2). You choose VLAN, /31 IPs, and routing cost.
- **Tunnel:** WireGuard (current) over the internet/WAN. Optional. Fails with the ISP. Keep as backup after fiber is in.
- **Supernode:** Higher-level mesh-of-meshes over internet; AREDN docs prefer fast unmetered fiber for that role. Not a substitute for local dark-fiber DtD.
- Routing prefers lowest cost. DtD is very cheap. Raise tunnel weight so fiber is primary and internet tunnel is failover.
- Typical hAP port pattern: Port 1 WAN (untagged, internet/tunnel), Ports 2–4 LAN (untagged, phones/PCs), Port 5 DtD (VLAN 2 tagged).

---

## Sources referenced in the chat

- Maryland Broadband Cooperative / UMMS rural hospital dark fiber
- Lightpath St. John’s Episcopal Hospital dark fiber case study
- ANSI/TIA-1179 healthcare cabling
- Joint Commission emergency management communications (primary and secondary means)
- AREDN documentation: DtD, VLAN 2, xlinks, supernodes, tunnels
- City of Warner Robins municipal fiber WAN (A2D / ~28 miles, city facilities)
- Houston County 911 CAD/RMS fiber connection to city network
- Emory Healthcare integration of Houston Healthcare (June 2025)
- WM4B repeaters at Houston Medical Center
- Georgia ARES Hospital Net
- Examples: Blount County TN MACNet; Lakeland FL municipal dark fiber to hospital; Lucas County OH ARES AREDN hospital/EOC grant; Lane County OR AREDN including fiber transit
