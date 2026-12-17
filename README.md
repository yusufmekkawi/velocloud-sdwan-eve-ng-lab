# VeloCloud (Arista) SD-WAN Lab on EVE-NG

A hub-and-spoke SD-WAN lab with a dual underlay (Internet + simulated MPLS), built for hands-on troubleshooting and incident-style drills.

> **Status:** built and tested on EVE-NG CE 6.2.0-4 (Ubuntu 22.04, running as a Proxmox VM with 4 vCPU and about 47 GB RAM). The Orchestrator, Gateway and three edges come up and are managed under one customer. Cloud VPN with the hub works, and the four drills below were run. Certificates are **deactivated** as a lab workaround (see [Known limitations](#known-limitations)). Versions: Orchestrator 7.0.0.1, Gateway 7.0.0.0, Edge 6.4.3.0. Confirm in the Arista release notes that this mix is supported for anything beyond a lab.

## Topology

```
 [VCO] --- SVC-NET --- [R-INET (MikroTik CHR)] --- GW-PUB --- [VCG]
 13.1.1.102     13.1.1.254   |     |     |
                    HUB-INET  BR1-INET  BR2-INET
                        |        |         |
                  [HUB-EDGE] [BR1-EDGE] [BR2-EDGE]
                        |        |         |
                    HUB-MPLS  BR1-MPLS  BR2-MPLS
                        \        |        /
                         [R-MPLS (MikroTik CHR)]

  Each edge also has a LAN port to a VPCS test PC (PC-HUB, PC-BR1, PC-BR2).
```

R-MPLS deliberately has **no route** to SVC-NET, so the MPLS underlay cannot reach the Orchestrator or the Gateway. That is what makes the management-plane behaviour in Drill 1 interesting.

## Address plan

| Segment | Subnet | Notes |
|---|---|---|
| SVC-NET | 13.1.1.0/24 | VCO .102, R-INET .254 |
| GW-PUB | 13.1.2.0/24 | VCG .1, R-INET .254 |
| HUB / BR1 / BR2 Internet | 100.64.10.0/24, 100.64.11.0/24, 100.64.12.0/24 | DHCP from R-INET, gateway .1 |
| HUB / BR1 / BR2 MPLS | 172.16.10.0/24, 172.16.11.0/24, 172.16.12.0/24 | DHCP from R-MPLS, gateway .1 |
| HUB / BR1 / BR2 LAN | 10.10.0.0/24, 10.10.1.0/24, 10.10.2.0/24 | Edge is .1 (on VLAN 1), PC is .2 |

## Port mapping

| Node | Port label in EVE | Connects to |
|---|---|---|
| VCO | eth0/mgmt | SVC-NET |
| VCG | Internet | GW-PUB |
| Edge | G2 | LAN (test PC) |
| Edge | G3 | WAN1, Internet underlay |
| Edge | G4 | WAN2, MPLS underlay |
| R-INET | ether1, ether3 to ether6 | SVC-NET, GW-PUB, HUB-INET, BR1-INET, BR2-INET |
| R-MPLS | ether1 to ether3 | HUB-MPLS, BR1-MPLS, BR2-MPLS |

Edge GE1 and GE2 are the default LAN ports and GE3 and up are WAN ports, per Arista's documentation.

## Image preparation (not included in this repo)

VeloCloud and MikroTik images must not be committed to GitHub. Place them on the EVE-NG server under `/opt/unetlab/addons/qemu/`. Each folder name must start with the template prefix, and each disk must sit directly inside the folder:

| Folder | Contents |
|---|---|
| `veloorch-7.0.0.1/` | `virtioa.qcow2` (rootfs), `virtiob.qcow2`, `virtioc.qcow2`, `virtiod.qcow2` (store disks) |
| `velogw-7.0.0.0/` | `virtioa.qcow2` (Gateway KVM qcow2) |
| `veloedge-6.4.3.0/` | `virtioa.qcow2` (Edge KVM qcow2, unzipped) |
| `mikrotik-7.24.8/` | `hda.qcow2`, converted from the CHR raw image with `qemu-img convert -O qcow2 chr-7.24.8.img hda.qcow2` |

Then run:

```
/opt/unetlab/wrappers/unl_wrapper -a fixpermissions
```

## Resource sizing

| Node | vCPU | RAM |
|---|---|---|
| VCO | 4 | 20 GB |
| VCG | 4 | 8 GB |
| Each Edge | 2 | 4 GB |
| Each MikroTik CHR | 1 | 256 MB |
| VPCS | - | negligible |

On a **4 vCPU** host the lab runs, but slowly. The first VCO boot took 13 to 30 minutes, and CPU steal reached 30 to 60% while other nodes were starting. More vCPU would help far more than more RAM. Start nodes in stages (see [Bring-up order](#bring-up-order)).

The free CHR license limits throughput (about 1 Mbit/s, as far as I know). That is fine for control-plane and failover drills but not for throughput tests.

## Console notes

- **VCO** prints its boot output to the VGA display, not the serial port. Use the **VNC** console for it. The **VCG** and the **edges** work with telnet.
- Use the QEMU options from the EVE template (`-vga std -usbdevice tablet -boot order=dc -cpu host`). Custom options that include `-nodefaults` remove the VGA device.
- Repeated `blk_update_request: I/O error, dev fd0` lines on the VCO console are harmless. They come from QEMU's empty virtual floppy.
- You cannot paste into the EVE HTML5/VNC console. SSH to the EVE host (or use telnet to the node's port, 32768 plus the node id) from PuTTY instead, where pasting works.

## Gotchas when starting VCO and VCG

**1. Missing overlay disks.** On my EVE server, VCO and VCG nodes died after about 0.1 second with `Failed to start node`. EVE had not created their per-node overlay disks (`virtioa.qcow2`, plus b, c and d for the VCO) in `/opt/unetlab/tmp/0/<lab-id>/<node-id>/`, although it did for the edges. I do not know why. Create them by hand:

```
cd /opt/unetlab/tmp/0/<lab-id>/<node-id>/
/opt/qemu-2.12.0/bin/qemu-img create -f qcow2 \
  -b /opt/unetlab/addons/qemu/<image-folder>/virtioa.qcow2 -F qcow2 virtioa.qcow2
chown root:unl virtioa.qcow2
```

Repeat for `virtiob`, `virtioc` and `virtiod` on the VCO. **Wiping a node deletes these overlays**, so recreate them afterwards.

**2. Duplicate `-cdrom`.** QEMU 2.12 refuses two `-cdrom` options. If you add the cloud-init ISO to the node options with `sed`, make it idempotent. Check the result with `grep -o -- '-cdrom' <lab-file> | wc -l`. It should print one per node that has an ISO.

## Cloud-init (NoCloud)

The Orchestrator, Gateway and edges have no default password. They are configured at first boot from a small ISO labelled `cidata` that holds `meta-data` and `user-data` (and `network-config` for the VCG). Replace `CHANGE_ME` with your own password and avoid `:` and spaces. The password sits in plain text in the ISO, so **never commit the ISOs or the user-data files**.

**VCO** `meta-data`:

```
instance-id: vco01
local-hostname: vco-01
network-interfaces: |
  auto eth0
  iface eth0 inet static
    address 13.1.1.102
    network 13.1.1.0
    netmask 255.255.255.0
    broadcast 13.1.1.255
    gateway 13.1.1.254
    dns-nameservers 13.1.1.254
```

**VCO** `user-data`. The login is `vcadmin` with the password you set here. The Orchestrator UI super user is the one you list under `super_users`:

```
#cloud-config
password: CHANGE_ME
chpasswd: {expire: False}
ssh_pwauth: True
vco:
  super_users:
    list: |
      admin@eve.lab:CHANGE_ME
    remove_default_users: True
  system_properties:
    list: |
      mail.smtp.port:25
      mail.smtp.host:smtp.example.com
      service.maxmind.enable:False
      network.public.address:13.1.1.102
```

The VCO only creates that super user once its API is fully up, and the login page can say "Invalid username or password" until then. Wait and retry. The default users (`super@velocloud.net` and so on) are disabled by `remove_default_users`.

**VCG** `user-data` (the activation key comes from the Orchestrator, see below):

```
#cloud-config
password: CHANGE_ME
chpasswd: {expire: False}
ssh_pwauth: True
velocloud:
  vcg:
    vco: 13.1.1.102
    activation_code: XXXX-XXXX-XXXX
    vco_ignore_cert_errors: true
```

**VCG** `network-config` (version 2): `eth0` with `13.1.2.1/24` and gateway `13.1.2.254`, `eth1` with `dhcp4: false`.

**Edge** `user-data` (one ISO per edge, each with its own activation code):

```
#cloud-config
password: CHANGE_ME
chpasswd: { expire: False }
ssh_pwauth: True
velocloud:
  vce:
    vco: 13.1.1.102
    activation_code: XXXX-XXXX-XXXX
    vco_ignore_cert_errors: true
```

Build each ISO into the image folder, because EVE only exposes that path to the node, then add it to the node's QEMU options:

```
genisoimage -output /opt/unetlab/addons/qemu/<image-folder>/<name>.iso -volid cidata -joliet -rock user-data meta-data
```

If a gateway does not activate from cloud-init, you can run the activation by hand on the VCG: `activate.py -i -f -p -s 13.1.1.102 <activation key>` (`-i` ignores certificate errors).

## Underlay configs (RouterOS 7.24.8)

First boot: log in as `admin` with an empty password and answer `n` if asked to show the license.

**R-INET**

```
/system identity set name=R-INET
/ip dhcp-client remove [find]
/ip address add address=13.1.1.254/24 interface=ether1 comment=SVC-NET
/ip address add address=13.1.2.254/24 interface=ether3 comment=GW-PUB
/ip address add address=100.64.10.1/24 interface=ether4 comment=HUB-INET
/ip address add address=100.64.11.1/24 interface=ether5 comment=BR1-INET
/ip address add address=100.64.12.1/24 interface=ether6 comment=BR2-INET
/ip pool add name=pool-hub ranges=100.64.10.10-100.64.10.100
/ip pool add name=pool-br1 ranges=100.64.11.10-100.64.11.100
/ip pool add name=pool-br2 ranges=100.64.12.10-100.64.12.100
/ip dhcp-server add name=dhcp-hub interface=ether4 address-pool=pool-hub lease-time=1d disabled=no
/ip dhcp-server add name=dhcp-br1 interface=ether5 address-pool=pool-br1 lease-time=1d disabled=no
/ip dhcp-server add name=dhcp-br2 interface=ether6 address-pool=pool-br2 lease-time=1d disabled=no
/ip dhcp-server network add address=100.64.10.0/24 gateway=100.64.10.1 dns-server=8.8.8.8
/ip dhcp-server network add address=100.64.11.0/24 gateway=100.64.11.1 dns-server=8.8.8.8
/ip dhcp-server network add address=100.64.12.0/24 gateway=100.64.12.1 dns-server=8.8.8.8
```

**R-MPLS**

```
/system identity set name=R-MPLS
/ip dhcp-client remove [find]
/ip address add address=172.16.10.1/24 interface=ether1 comment=HUB-MPLS
/ip address add address=172.16.11.1/24 interface=ether2 comment=BR1-MPLS
/ip address add address=172.16.12.1/24 interface=ether3 comment=BR2-MPLS
/ip pool add name=pool-hub ranges=172.16.10.10-172.16.10.100
/ip pool add name=pool-br1 ranges=172.16.11.10-172.16.11.100
/ip pool add name=pool-br2 ranges=172.16.12.10-172.16.12.100
/ip dhcp-server add name=dhcp-hub interface=ether1 address-pool=pool-hub lease-time=1d disabled=no
/ip dhcp-server add name=dhcp-br1 interface=ether2 address-pool=pool-br1 lease-time=1d disabled=no
/ip dhcp-server add name=dhcp-br2 interface=ether3 address-pool=pool-br2 lease-time=1d disabled=no
/ip dhcp-server network add address=172.16.10.0/24 gateway=172.16.10.1
/ip dhcp-server network add address=172.16.11.0/24 gateway=172.16.11.1
/ip dhcp-server network add address=172.16.12.0/24 gateway=172.16.12.1
```

**Test PCs (VPCS)**

```
PC-HUB> ip 10.10.0.2/24 10.10.0.1
PC-HUB> save
PC-BR1> ip 10.10.1.2/24 10.10.1.1
PC-BR1> save
PC-BR2> ip 10.10.2.2/24 10.10.2.1
PC-BR2> save
```

## Reaching the Orchestrator UI from your PC

The Orchestrator sits on an isolated EVE network, so your PC cannot reach it directly. One way that needs no changes on the network side:

1. On the EVE host, find the bridge for SVC-NET with `brctl show` (for example `vnet0_1`) and give the host an address on it: `ip addr add 13.1.1.250/24 dev <bridge>`. Do the same for GW-PUB if you want to SSH to the VCG (for example `13.1.2.250/24`). **These addresses vanish when the lab or its bridges are recreated.**
2. In PuTTY, open a session to the EVE host and add a **dynamic** SSH tunnel on source port `1080` (Connection > SSH > Tunnels).
3. In Firefox, set a SOCKS v5 proxy `127.0.0.1:1080` and tick "Proxy DNS when using SOCKS v5".
4. Open `https://13.1.1.102/operator` and accept the certificate warning.

## Bring-up order

1. R-INET and R-MPLS, then paste the configs above. **R-INET must be running before anything else**, otherwise nothing reaches the Orchestrator.
2. VCO, **alone**. Wait until the UI loads, which can take a long time on 4 vCPU.
3. Create the customer in the Orchestrator and the gateway (see below), then start the VCG.
4. Start the edges **one at a time**: HUB-EDGE, then BR1-EDGE, then BR2-EDGE. Create each edge in the Orchestrator first and put its activation code in its cloud-init ISO.
5. Start the PCs and test LAN-to-LAN reachability between sites.

## Orchestrator configuration

Everything below was done as the operator user, at `Configure > Edges` under the customer.

**Customer and gateway.** Create the customer and set **Default Edge Authentication** to *Certificate Deactivated* (see [Known limitations](#known-limitations)). Create the gateway and disable its certificate option when you create it, which gives an activation key that works.

**LAN on VLAN 1.** The default (Quick Start) profile puts GE1 and GE2 on switched VLAN 1 ("Corporate"), and that VLAN is inherited by the edge and cannot be deleted at the edge level. Leaving VLAN 1 without an IP gives the validation error `Missing cidr IP address VLAN id [1]` and the edge cannot be saved. Fix it by overriding VLAN 1 on each edge and giving it the gateway address:

| Edge | VLAN 1 address | Advertise |
|---|---|---|
| HUB-EDGE | 10.10.0.1/24 | on |
| BR1-EDGE | 10.10.1.1/24 | on |
| BR2-EDGE | 10.10.2.1/24 | on |

A PC on either GE1 or GE2 then reaches its edge.

**WAN links.** GE3 (Internet) stays on DHCP with auto-detect. For GE4 (MPLS): DHCP, WAN overlay enabled, then change its WAN link from *Auto-Detect* to **User Defined**, Link Type **Private Overlay**, Private Network Name `LAB-MPLS`. Leaving GE4 on auto-detect makes the edge look for the public gateway over R-MPLS, which has no route to it.

**Cloud VPN.** In the edge profile, turn Cloud VPN on, tick **Branch to Hubs**, and designate HUB-EDGE as the hub with **Edit Hubs**. The MPLS tunnels to the hub only appeared after this step.

## Business policy

The rules below are applied on BR1-EDGE (`Configure > Edges > BR1-EDGE > Business Policy`). Test with ping-style traffic on the matching port from PC-BR1 to PC-HUB and watch `Monitor > Edges > BR1-EDGE > Flows` and `Links`.

| # | Rule | Match | Action |
|---|---|---|---|
| 1 | VOICE | Application RTP | Priority High, Multi-Path, WAN Link MPLS **Preferred** |
| 2 | DNS | UDP port 53 | Priority High, Multi-Path, Link Steering Transport Group Public Wired |
| 3 | BUSINESS-APP | TCP 443 to 10.10.0.0/24 | Priority High, Multi-Path, Link Steering Auto |
| 4 | MGMT | TCP 22 | Priority Normal, Multi-Path, Link Steering Auto |
| 5 | BULK | TCP 873 | Priority Low, Multi-Path, Rate Limit, WAN Link Internet **Mandatory** |
| 6 | DEFAULT | Any | Priority Normal, Multi-Path, Auto |

**What the Flows tab showed** (VPCS traffic from PC-BR1 to PC-HUB, filtered on the hub PC): TCP 873 matched BULK and stayed on GE3, TCP 443 matched BUSINESS-APP, and UDP 53 matched DNS. The DNS flows appeared on both GE3 and GE4. DNS is *Preferred*, and the lab underlay is noisy, so I read the GE4 flow as a move off a link that missed its SLO, but I did not confirm that. The VOICE rule is untested, because VPCS cannot generate RTP.

*Preferred* moves traffic to the next best link if the chosen link fails or misses its SLO. *Mandatory* drops the traffic if the chosen link is unavailable. Rule 5 uses Mandatory on purpose, to keep bulk traffic off MPLS even when the Internet link dies. The business policy applies to traffic **leaving** the edge. The hub's own policy decides the return direction.

## Incident drills

| Drill | How to trigger | What to capture for the RCA |
|---|---|---|
| 1. Internet brown-out at BR1 | `/interface disable ether5` on R-INET | Link-down time, edge status in the Orchestrator, data-plane impact |
| 2. MPLS partial failure | Firewall filter on R-MPLS dropping traffic from BR1's MPLS address | Link quality metrics, steering decisions |
| 3. Gateway failure | Power off VCG | Effect on branch-to-hub traffic, gateway status |
| 4. Orchestrator unreachable | `/interface disable ether1` on R-INET (SVC-NET), VCO keeps running | Edges keep forwarding, management is lost |

Each drill can be written up as a short incident report: timeline, impact, root cause, resolution.

**What I saw**

- **Drill 1.** GE3 on BR1 went dead at 09:07:30. The Orchestrator raised *Edge down* ("not communicating with the Orchestrator") at 09:09:16, about 1 minute 46 seconds later. PC-BR1 kept pinging PC-HUB with at most one timed-out ping, because the MPLS path to the hub stayed up. The edge talks to the Orchestrator over its Internet link only in this lab, so losing GE3 blinded the management plane while the data plane carried on. **An "Edge down" alert does not mean the site is down**, so check the data plane before escalating.
- **Drill 2.** BR1 still reported live telemetry, showed the MPLS link as degraded, and its MPLS traffic dropped to zero as steering moved traffic to the Internet link.
- **Drill 3.** The VCO showed VCG-01 as Offline. Branch-to-hub pings kept going.
- **Drill 4.** With `ether1` disabled, one ICMP packet was lost and traffic then continued in headless mode. This severs Edge-to-VCO and VCG-to-VCO control traffic. Edge-to-VCG tunnels are not affected, because the VCG sits on GW-PUB.

**Side note on Drill 1.** I also tried a transit link between R-MPLS and R-INET with static routes, and R-MPLS could then reach the Orchestrator over TCP 443 (HTTP 200). The edge still went down when GE3 died. Ping to the VCO times out either way, because the VCO does not answer ICMP, so test it over TCP. I did not test the **SD-WAN Service Reachable** option on the private overlay, which Arista's documentation describes for private links. I removed the transit link to keep the design simple.

## Known limitations

- **Certificates are deactivated** (customer edge authentication and the gateway), because certificate issuance failed on the lab Orchestrator and I did not find the root cause. Lab only. Production should use *Certificate Acquire*.
- **Kafka on the VCO** runs in a container with a fixed 2 GiB memory limit and was OOM-killed repeatedly while the host was CPU-starved. It settled once the VCO was started alone. Raising the VM's RAM does not change that limit.
- **VCO idle logout.** SSH sessions to the VCO time out when idle.
- **Host size.** A 4 vCPU host forces staged start-up and makes everything slow. Use more vCPU if you can.

## Publishing notes

- Commit only the `.unl`, this README and config text files.
- Never commit images, ISOs, `user-data` files, license keys, activation keys, real passwords or Orchestrator logs.
- Blur your host's IP address and any internal names in screenshots before posting.
