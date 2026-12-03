# Isolate a Work Laptop on a UniFi VLAN

This setup puts a laptop on its own VLAN and uses UniFi's **zone-based firewall**
(ZBF) to:

- permit the laptop to initiate **TCP** connections to the Default network on
  ports **80, 443, and 22**,
- permit **ICMP** (ping) from the laptop to the Default network,
- block Default-network devices from initiating connections **to** the laptop,
- leave internet access working.

## Requirements

The zone-based firewall shipped in UniFi Network **9.0.108** and needs gateway
firmware **4.1** or newer. If your console still shows the legacy
**Settings → Security → Traffic & Firewall Rules** screen, use the **Upgrade**
button there to migrate to zone-based rules before following this guide.

Menu wording moves between releases. The Policy Engine lives at:

- **9.4:** Settings → **Zones** (grid icon) and Settings → **Policy Table**
  (list icon)
- **9.3:** Settings → **Policy Engine → Zones**

Check **Settings → Networks** for a **Default Security Posture** option. Leave
it on **Allow All**; this guide gets its default-deny from a custom zone, not
from the global posture.

## 1. Create a network for the laptop

1. In UniFi Network, go to **Settings → Networks → Create New Network**.
2. Name it **Work Laptop**.
3. Set a VLAN ID that is not already in use, for example `20`.
4. Choose a subnet that does not overlap any existing network, for example
   `192.168.20.0/24`.
5. Enable DHCP, unless you manage addresses another way, and save.

Use a normal routed network, not a VLAN-only network. A VLAN-only network has
no gateway interface, so the gateway cannot route or filter it.

New networks are placed in the built-in **Internal** zone, where traffic to
every other internal network is allowed by a built-in policy you cannot edit.
Step 3 moves this network out of Internal.

## 2. Put the laptop on the new network

Choose the connection the laptop uses:

- **Wired:** In **Devices**, open the switch and set the laptop's switch port's
  network/VLAN to **Work Laptop**.
- **Wi-Fi:** Create or edit an SSID and assign **Work Laptop** as its network.
  Connect the laptop to that SSID.

Optionally, in **Clients**, create a DHCP reservation for the laptop. The
policies below match on networks rather than host addresses, so the reservation
is not required for them to work — it just keeps the address predictable.

## 3. Create a custom zone for the laptop

1. Open the Policy Engine's **Zones** view and choose **Create Zone**.
2. Name it **Work**.
3. Under **Networks / Interfaces**, add the **Work Laptop** network. Save.

A custom zone is default-deny. Out of the box, **Work** is blocked toward
Internal, VPN, Hotspot, DMZ, and itself, and allowed toward **External**
(internet) and **Gateway** (so DHCP and DNS from the gateway keep working).

This is what blocks Default-network devices from initiating connections to the
laptop — no reverse rule is needed. Avoid the one-click **Network Isolation**
toggle on the network itself; it silently generates its own policies.

## 4. Allow the specific traffic to Default

The protocol field takes one protocol, so TCP-with-ports and ICMP are two
separate policies. Create both from **Create Policy** (in Zones, or
Settings → Policy Table).

1. **Allow Work → Default (web and SSH):**
   - **Action:** Allow
   - **Source zone:** Work — **Source:** Work Laptop network
   - **Destination zone:** Internal — **Destination:** Default network
   - **Protocol:** TCP
   - **Destination ports:** `80, 443, 22`
   - **Auto Allow Return Traffic:** enabled
2. **Allow Work → Default (ICMP):**
   - Same source and destination as above
   - **Protocol:** ICMP
   - **Auto Allow Return Traffic:** enabled

Both are allow policies above a built-in block, so their order relative to each
other does not matter. Keep them above any manual block policy you add later.

## 5. Check the zone matrix

In the **Zones** view, confirm the **Work** row reads:

- **Block All** toward Internal, VPN, Hotspot, DMZ, and Work itself
- **Allow All** toward External and Gateway
- a **Custom** or partially-allowed state toward Internal, reflecting the two
  policies from step 4

Scope notes:

- The allow policies are one-directional. Default-network devices still cannot
  start new connections to the laptop; only replies to the laptop's own
  connections come back.
- Nothing on UDP is permitted to Default. **If the laptop's DNS server is on
  the Default network** — a Pi-hole, AdGuard, or domain controller — name
  resolution will break. Either point the laptop at the gateway for DNS, or add
  an allow policy for UDP (and TCP) port 53 to that host.
- Because the zone is default-deny toward all internal networks, the laptop is
  also isolated from any other VLANs, not just Default. Add further allow
  policies if it needs them.
- Do not block the **Gateway** zone: that is what serves DHCP and DNS from the
  router.

## 6. Verify

From the laptop, test a known Default-network device:

- `ping` to that host should succeed.
- A web service on port 80 or 443 should connect.
- SSH on port 22 should connect.
- Another TCP port on that host should fail.
- From a Default-network machine, try to reach the laptop — SSH, a ping, a
  shared folder. All of it should fail. This is the direction the custom zone
  is protecting.

Blocked traffic is dropped, not rejected, so failures appear as timeouts rather
than immediate errors. Give each negative test time to time out before calling
it a pass.

If a permitted connection fails, check the target device's firewall and
services too. UniFi rules can permit traffic through the gateway, but cannot
make a service listen or override the destination device's own firewall.
