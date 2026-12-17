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

## DNS (Cloudflare, managed by hand)

external-dns only publishes proxied Gateway routes, so the mail records are
created directly in Cloudflare, each with a comment pointing back here. All
must be DNS-only (grey cloud) - Cloudflare's proxy doesn't carry SMTP/IMAP.

| Record | Value |
| --- | --- |
| `mail` A | `51.68.142.142` (the VPS) |
| `v1-ed25519-20261217._domainkey` TXT | Stalwart DKIM (ed25519) |
| `v1-rsa-20261217._domainkey` TXT | Stalwart DKIM (rsa2048) |
| `_dmarc` TXT | `v=DMARC1; p=quarantine; rua=mailto:postmaster@jenya.lol` |
| `_imaps._tcp` SRV | `0 1 993 mail.jenya.lol` |
| `_submissions._tcp` SRV | `0 1 465 mail.jenya.lol` |
| `@` MX | `10 mail.jenya.lol` |
| `@` TXT (SPF) | `v=spf1 include:spf.smtp2go.com -all` |
| `s864439._domainkey` CNAME | `dkim.smtp2go.net` (smtp2go DKIM) |
| `em864439` CNAME | `return.smtp2go.net` (smtp2go return-path / bounces) |

Stalwart's DKIM management is set to Manual so these keys don't rotate.
Current values: Stalwart WebUI, or the `dnsZoneFile` property of the domain.

Not published: TLSA (cert-manager issues a new key on every renewal), and
MTA-STS / autoconfig (need HTTPS on mail.jenya.lol, which the VPS doesn't
forward).

Cut over from Cloudflare Email Routing on 2026-12-17. Outbound goes
through smtp2go (SMTP user `stalwart-jenya-lol`, password in the Stalwart
secret as `SMTP2GO_PASSWORD`), so SPF only lists smtp2go. DMARC is at
`quarantine` after a Port25 verifier test passed SPF + both aligned DKIM keys.

LLMNR is disabled on the VPS (`/etc/systemd/resolved.conf.d/no-llmnr.conf`);
it was listening publicly on 5355.
