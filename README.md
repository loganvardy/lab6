# Lab 6: WireGuard Hub-and-Spoke VPN

## Prerequisites

Docker, Containerlab (via OrbStack VM and Docker-in-Docker)

## Commands Used (and Workarounds)

```bash
mkdir -p keys/
```

```bash
# Deploy Containerlab
docker run --rm -it --privileged --network host --pid=host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/run/netns:/var/run/netns \
  -v /etc/hosts:/etc/hosts \
  -v "$(pwd)":"$(pwd)" \
  -w "$(pwd)" \
  ghcr.io/srl-labs/clab clab deploy -t "$(pwd)/lab.clab.yml"
```

```bash
# Redeploy Containerlab with --reconfigure
docker run --rm -it --privileged --network host --pid=host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/run/netns:/var/run/netns \
  -v /etc/hosts:/etc/hosts \
  -v "$(pwd)":"$(pwd)" \
  -w "$(pwd)" \
  ghcr.io/srl-labs/clab clab deploy -t "$(pwd)/lab.clab.yml" --reconfigure
```

```bash
# Destroy Containerlab and clean up
docker run --rm -it --privileged \
  --network host \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/run/netns:/var/run/netns \
  -v /etc/hosts:/etc/hosts \
  -v /var/lib/docker/containers:/var/lib/docker/containers \
  --pid="host" \
  -v $(pwd):$(pwd) \
  -w $(pwd) \
  ghcr.io/srl-labs/clab containerlab destroy -t lab.clab.yml --cleanup
```

## Tests & Results

### Test 1: Multi-Peer Hub Handshake Verification (`hq-gw`)
Verify that the central Hub (`hq-gw`) has a single active `wg0` interface on UDP port `51820` with **two** distinct authenticated peers (`branch-east` and `branch-west`) showing recent cryptographic handshakes and non-zero received byte counters.

```bash
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```
* **Expected Output:** Displays `interface: wg0` on `listening port: 51820` with two separate `peer:` blocks—one for `198.51.100.2:51820` (`allowed ips: 172.31.0.2/32, 10.20.0.0/24`) and one for `203.0.113.2:51820` (`allowed ips: 172.31.0.3/32, 10.30.0.0/24`)—both reporting a `latest handshake` timestamp and non-zero `received` transfer bytes.

#### Results
```text
interface: wg0
  public key: KO7P1/ai2mHfO0eg6PhPU6ccBmo+igraJAWBa9PEflo=
  private key: (hidden)
  listening port: 51820

peer: hqFgo7oWgGCjBa4GkMRIdBb5BhKmOoh0QRTjel6shxE=
  endpoint: 203.0.113.2:51820
  allowed ips: 172.31.0.3/32, 10.30.0.0/24
  latest handshake: 1 minute, 32 seconds ago
  transfer: 680 B received, 184 B sent

peer: /4b9qAflYb7KCLmgrAFKsRm0qMgFwEv6Zc0kCkX+sX0=
  endpoint: 198.51.100.2:51820
  allowed ips: 172.31.0.2/32, 10.20.0.0/24
  latest handshake: 1 minute, 38 seconds ago
  transfer: 680 B received, 184 B sent
```

#### Explanation
A successful handshake has taken place. The transfer appears to have been a success, as both byte counts are non-zero. While it connected to both peers at a different time, the handshake was still successful. Both of these confirm traffic going through `hq-gw`'s WireGuard port.

### Test 2: Spoke-to-Hub Application Access (`host-east` to `hq-server`)
Verify that a client in Branch East (`10.20.0.10`) can retrieve the internal HTTP status payload hosted at HQ (`10.10.0.100:8080`) over the encrypted tunnel.

```bash
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0
```
* **Expected Output:** `HTTP/1.0 200 OK` response containing `{"hub":"hq-server","vpn":"operational"}`.

#### Results
```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.11
Date: Thu, 10 Dec 2026 20:46:16 GMT
Content-type: application/json
Content-Length: 32
Last-Modified: Thu, 10 Dec 2026 20:39:27 GMT

{"hub":"hq-server","vpn":"operational"}
```

#### Explanation
`200` is the status code for OK, meaning that no errors were found. This confirms that Branch East received the payload over the tunnel.

### Test 3: Hub-and-Spoke Inter-Branch Routing (`host-east` to `host-west`)
Verify that traffic from Branch East (`10.20.0.10`) to Branch West (`10.30.0.10`) is routed into the WireGuard overlay, decrypted by `hq-gw`, re-encrypted toward `branch-west`, and delivered successfully.

```bash
docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
```
* **Expected Output:** `4 packets transmitted, 4 packets received, 0% packet loss`

#### Results
```text
PING 10.30.0.10 (10.30.0.10): 56 data bytes
64 bytes from 10.30.0.10: seq=0 ttl=61 time=1.805 ms
64 bytes from 10.30.0.10: seq=1 ttl=61 time=1.012 ms
64 bytes from 10.30.0.10: seq=2 ttl=61 time=1.351 ms
64 bytes from 10.30.0.10: seq=3 ttl=61 time=1.077 ms

--- 10.30.0.10 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 1.012/1.311/1.805 ms
```

#### Explanation
Traffic is flowing properly across the tunnel, even after decryption and re-encryption from `branch-east` through `hq-gw` to `branch-west`. There is no packet loss, meaning there were no connection troubles. That means the Hub-and-Spoke topology was set up properly.

### Test 4: Tunnel Overlay Hop Verification (`traceroute` Across VPN)
Verify that packets traveling from `host-west` (`10.30.0.10`) to `hq-server` (`10.10.0.100`) traverse the WireGuard tunnel IP (`172.31.0.1`) rather than exposing public ISP router hops (`192.0.2.1` / `203.0.113.1`).

```bash
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```
* **Expected Output:** Shows 3 hops: `10.30.0.1` (`branch-west`), `172.31.0.1` (`hq-gw` tunnel interface), and `10.10.0.100` (`hq-server`), with **zero** public ISP IP addresses visible.

#### Results
```text
traceroute to 10.10.0.100 (10.10.0.100), 30 hops max, 46 byte packets
 1  10.30.0.1  0.006 ms  0.003 ms  0.002 ms
 2  172.31.0.1  0.810 ms  0.242 ms  0.221 ms
 3  10.10.0.100  0.255 ms  0.167 ms  0.150 ms
```

#### Explanation
The hops have been shown across the private interfaces between `branch-west`, `hq-gw`, and `hq-server`. No connection troubles have been found here, and no public IPs are exposed.

### Test 5: Cryptokey Routing Isolation (`AllowedIPs` Spoof Drop Test)
Verify that `hq-gw` enforces strict source-IP validation via `AllowedIPs` by dropping packets sourced from an unauthorized subnet (`10.99.0.10/24`) injected on `host-west`.

```bash
docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
```
* **Expected Output:** `2 packets transmitted, 0 packets received, 100% packet loss`

#### Results
```text
PING 10.10.0.100 (10.10.0.100) from 10.99.0.10: 56 data bytes

--- 10.10.0.100 ping statistics ---
2 packets transmitted, 0 packets received, 100% packet loss
```

#### Explanation
There is full packet loss, as the subnet that attempted to ping was not granted permission in `AllowedIPs`. This shows that `hq-gw` is enforcing the security policy.
