# Isolate a Work Laptop on a UniFi VLAN

This setup puts a laptop on its own VLAN and uses UniFi's **zone-based firewall**
(ZBF) to:

- permit the laptop to initiate **TCP** connections to the Default network on
  ports **80, 443, 22, and 6443** (6443 is the OpenShift API for the `home` and
  `hub` clusters),
- permit **ICMP** (ping) from the laptop to the Default network,
- block Default-network devices from initiating connections **to** the laptop,
  with one narrow exception for the OIDC callback on port **8080**,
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

1. **Allow Work → Default (web, SSH, and OpenShift API):**
   - **Action:** Allow
   - **Source zone:** Work — **Source:** Work Laptop network
   - **Destination zone:** Internal — **Destination:** Default network
   - **Protocol:** TCP
   - **Destination ports:** `80, 443, 22, 6443`
   - **Auto Allow Return Traffic:** enabled
2. **Allow Work → Default (ICMP):**
   - Same source and destination as above
   - **Protocol:** ICMP
   - **Auto Allow Return Traffic:** enabled

Both are allow policies above a built-in block, so their order relative to each
other does not matter. Keep them above any manual block policy you add later.

Port **6443** is what `oc login https://api.home.ocplab.com:6443` and
`https://api.hub.ocplab.com:6443` talk to. Both names, along with
`sso.ocplab.com`, resolve to the HAProxy front end at **192.168.1.2** on the
Default network, so this one policy covers both clusters and Keycloak. Without
6443 the login fails before the browser is ever opened.

## 5. Allow the OIDC callback to the laptop

`~/.local/bin/ocl` logs in with the OIDC exec plugin:

```
oc login "https://api.${CLUSTER}.ocplab.com:6443" --exec-plugin=oc-oidc \
    --issuer-url=https://sso.ocplab.com/realms/ocplab \
    --client-id=oc-cli \
    --extra-scopes=email,groups,profile --callback-port=8080 --auto-open-browser
```

`--callback-port=8080` makes the plugin start a short-lived HTTP listener on
port **8080** on the laptop and register a redirect URI pointing at it. The
authorization code comes back to that listener to complete the login.

In the default flow that redirect is delivered by the browser `--auto-open-browser`
launched **on the laptop itself**, so it stays on loopback and no firewall
policy is involved. Add the policy below if the callback actually crosses the
network — the plugin bound to `0.0.0.0` rather than loopback, the browser step
done from another machine, or the Keycloak client registered with the laptop's
VLAN address instead of `localhost`. It is harmless to have in place either
way.

**Allow OpenShift → Work (OIDC callback):**

- **Action:** Allow
- **Source zone:** Internal — **Source:** `192.168.1.2` (IP address), the
  HAProxy front end for `home`, `hub`, and `sso`
- **Destination zone:** Work — **Destination:** Work Laptop network
- **Protocol:** TCP
- **Destination ports:** `8080`
- **Auto Allow Return Traffic:** enabled

This policy must sit **above** the built-in Internal → Work block, which is
what otherwise stops the Default network from reaching the laptop at all.

Two things to keep in mind:

- This is a deliberate hole in the laptop's isolation. Scoping the source to
  the single host `192.168.1.2` rather than the whole Default network keeps it
  as small as possible; if you later move the clusters off HAProxy, widen the
  source to just those node addresses, not to the Default network.
- The laptop's own firewall still applies. On Fedora, `firewalld` blocks 8080
  inbound by default. Open it only on the work zone's interface, and only if
  you need the cross-network callback:

  ```
  sudo firewall-cmd --add-port=8080/tcp   # not --permanent; login-time only
  ```

## 6. Check the zone matrix

In the **Zones** view, confirm the **Work** row reads:

- **Block All** toward VPN, Hotspot, DMZ, and Work itself
- **Allow All** toward External and Gateway
- a **Custom** or partially-allowed state toward Internal, reflecting the two
  policies from step 4

The **Internal → Work** cell should also read **Custom** rather than
**Block All**, reflecting the port 8080 policy from step 5.

Scope notes:

- The step 4 policies are one-directional. Apart from port 8080 from
  `192.168.1.2`, Default-network devices still cannot start new connections to
  the laptop; only replies to the laptop's own connections come back.
- Nothing on UDP is permitted to Default. **If the laptop's DNS server is on
  the Default network** — a Pi-hole, AdGuard, or domain controller — name
  resolution will break. Either point the laptop at the gateway for DNS, or add
  an allow policy for UDP (and TCP) port 53 to that host.
- Because the zone is default-deny toward all internal networks, the laptop is
  also isolated from any other VLANs, not just Default. Add further allow
  policies if it needs them.
- Do not block the **Gateway** zone: that is what serves DHCP and DNS from the
  router.

## 7. Verify

From the laptop, test a known Default-network device:

- `ping` to that host should succeed.
- A web service on port 80 or 443 should connect.
- SSH on port 22 should connect.
- Another TCP port on that host should fail.
- From a Default-network machine, try to reach the laptop — SSH, a ping, a
  shared folder. All of it should fail. This is the direction the custom zone
  is protecting. Port 8080 is the one exception, and only from `192.168.1.2`.

Then test the OpenShift path:

- `curl -k https://api.home.ocplab.com:6443/healthz` should return `ok`, and
  the same for `api.hub.ocplab.com`. If this times out, step 4's port 6443 is
  missing.
- `ocl home` and `ocl hub` should both complete the browser login and leave a
  working context. A login that opens the browser, succeeds in Keycloak, and
  then hangs waiting for the callback points at step 5 or at the laptop's own
  `firewalld`.
- `oc whoami` should print your username after each login.

Blocked traffic is dropped, not rejected, so failures appear as timeouts rather
than immediate errors. Give each negative test time to time out before calling
it a pass.

If a permitted connection fails, check the target device's firewall and
services too. UniFi rules can permit traffic through the gateway, but cannot
make a service listen or override the destination device's own firewall.
