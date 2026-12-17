# Mail relay VPS

Public entry point for internet mail to Stalwart
(`kubernetes/apps/default/stalwart`), since the home connection doesn't
expose any ports. OVH VPS `51.68.142.142` (Debian 13), user `debian`.

```
internet ──25/465/993──▶ VPS HAProxy ──PROXY v2 over WireGuard──▶ Stalwart pod (10.99.0.2)
                          10.99.0.1                               wg sidecar dials out from home
```

Outbound mail does not go through here: Stalwart relays it via smtp2go.

## Files

- `wg0.conf` → `/etc/wireguard/wg0.conf`. The VPS private key is
  `/etc/wireguard/server.key`, generated on the VPS and never copied off it.
  The cluster end's config (with its private key) is the SOPS secret
  `kubernetes/apps/default/stalwart/app/wireguard.sops.yaml`.
- `haproxy.cfg` → `/etc/haproxy/haproxy.cfg`.

## Rebuilding

```sh
sudo apt-get install -y wireguard-tools haproxy
sudo sh -c 'umask 077; wg genkey > /etc/wireguard/server.key'
sudo wg pubkey < /etc/wireguard/server.key   # put in the cluster secret's [Peer] PublicKey
sudo install -m 600 wg0.conf /etc/wireguard/wg0.conf
sudo install -m 644 haproxy.cfg /etc/haproxy/haproxy.cfg
sudo systemctl enable --now wg-quick@wg0
sudo systemctl restart haproxy
```

Stalwart must list `10.99.0.1/32` in `SystemSettings.proxyTrustedNetworks`,
or it rejects the PROXY headers (and anything from the VPS without one).
