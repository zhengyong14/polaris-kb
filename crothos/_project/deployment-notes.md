# Crothos: Deployment Notes

Reference for when the core is done (phase 10 onward). Nothing here is decided yet. Prices were checked in November 2026 and change often, so check them again before buying anything.

## Summary

| Question | Answer |
|---|---|
| Staging and production? | Production only. The local Docker Compose stack is the staging environment |
| Cheapest way to run it | At home on a machine you already own, reachable only through Tailscale: $0 |
| Cheapest public server | Hetzner CX23, 4 GB, about $7 a month |
| Spring Boot 3.5 okay? | Yes while only your own devices can reach it. Upgrade to 4.x before making it public |
| Memory needed | About 1.4 GB in total with capped containers. 2 GB is tight, 4 GB comfortable |

## Staging

A separate staging server costs money and upkeep, and it pays off only when other people depend on the app. These cover the same risks for free:

- CI must be green before merging to `main`.
- Tag every image with its commit, so a rollback is a redeploy of the previous tag.
- Back up Postgres nightly with `pg_dump`, to somewhere off the machine.
- Follow the safe-migration checklist in the PostgreSQL Notes. A bad migration is the one thing a rollback can't undo.

If someone starts relying on it, add staging as a second Compose project on the same machine, with smaller memory limits. The Docker and ELK Notes describe this.

## Memory sizing

| Process | Approximate memory |
|---|---|
| `app` JVM, capped heap | 400 MB |
| `batch` JVM, capped heap | 350 MB |
| Postgres, small settings | 250 MB |
| Redis | 30 MB |
| Caddy or nginx | 20 MB |
| Linux | 300 MB |
| **Total** | **about 1.35 GB** |

These are estimates. Set `mem_limit` per service, add a 1 to 2 GB swap file, and check the real numbers with `docker stats`. Don't run ELK on a small server: Elasticsearch alone wants more memory than everything else together. Use Dozzle or `docker compose logs` there.

## Hosting options

| Option | Cost | Good | Watch out |
|---|---|---|---|
| Home machine + Tailscale | $0 | Nothing exposed to the internet | Machine must stay on |
| Home machine + Cloudflare Tunnel | $0 plus a domain, about $10 a year | Public HTTPS without opening router ports | Now internet-facing |
| Oracle Always Free (ARM) | $0 | Lots of memory | Idle instances get reclaimed; a once-a-day job looks idle. Free allocation may have been cut in 2026 |
| Hetzner CX23 (4 GB, x86) | $7.09 a month including IPv4, excluding VAT | Cheapest reliable 4 GB | Servers in Europe and the US, so slower from Malaysia. Showed "not available" when checked; try other locations |
| Hetzner CAX11 (4 GB, ARM) | $7.59 a month | Same | Images must be built for ARM |
| AWS Lightsail 2 GB | $12 a month | Singapore region; CI/CD Notes cover it | 4 GB is $24, about three times Hetzner |

### Lightsail, if chosen

| Item | Pick | Cost |
|---|---|---|
| Instance | Linux/Unix, with IPv4, 2 GB | $12 a month |
| Region | Singapore | The Malaysia region gets only half the data-transfer allowance |
| Static IP, DNS | Included | $0 |
| Snapshots | Optional | $0.05 per GB per month |
| Object storage for `pg_dump` backups | Optional | $1 a month for 5 GB; free for the first year |

- Not needed: managed database ($15), container service ($7 and up), load balancer ($18), CDN. Crothos runs these itself in Docker.
- Offer seen on the Japanese pricing page, marked limited-time: the $5, $7 and $12 Linux bundles are free for 3 months, one bundle per account. Start the instance only when ready to deploy, so the free months aren't wasted.
- Set an AWS Budgets alert, for example at $5, when creating the account.
- Malaysia's service tax on digital services may be added. Check the first invoice.
- Expected bill after the free months: about $13 to $16 a month with backups.

### Why not the cheaper IPv6-only plans

They're cheaper because IPv4 addresses are scarce and now cost money. An IPv6-only server can only reach IPv6 sites, though. Many RSS feeds and price APIs are IPv4-only, and GitHub, where the images would live, has long lacked IPv6. Some home and mobile networks also can't reach IPv6-only servers. Not worth saving $2 a month.

## Hosting at home securely

1. Never forward router ports, and never use Tailscale Funnel, which makes a service public.
2. Turn on two-factor login for the account used to sign in to Tailscale.
3. Use a separate hosting Compose file. Publish `app` only on `127.0.0.1` and expose it with `tailscale serve`, which also gives HTTPS. Postgres and Redis get no published ports. By default, Docker ports are reachable from every network the machine is on, including shared Wi-Fi.
4. To give a friend access, share only that machine through Tailscale, and allow only the HTTPS port.
5. Turn off Tailscale key expiry for the server machine. Otherwise it drops off the network after about 180 days.
6. Keep the app's own security: strong admin password, login lockout, secrets in `.env`.
7. Encrypt the disk (BitLocker on Windows), keep the system updated, and back up the database to another drive or cloud storage.

### Keeping a laptop available

- Power settings: never sleep when plugged in, and closing the lid does nothing.
- Turn on an 80% charge limit if the laptop supports it.
- Set Windows Update active hours to cover 07:00. A missed scheduled run doesn't catch up by itself; run it manually through the admin endpoint.

## Hardware options

| Option | Upfront | Equivalent months of Hetzner (about RM30 a month) | Notes |
|---|---|---|---|
| Current laptop | RM0 | None | Start here |
| Used office mini PC (ThinkCentre Tiny, OptiPlex Micro) | Often a few hundred ringgit secondhand (rough estimate) | About 1 to 2 years | Best value for a dedicated box |
| New N100 or N150 mini PC, 16 GB | About US$349 median in the US, roughly RM1,500 | About 4 years | No current Malaysian listing found |
| GMKtec G10 (Ryzen 5 3500U, 16 GB) | Check the listing | Depends on price | Enough for Crothos; older chip uses a bit more power than an N100 |
| Mac mini (M6, 16 GB, 256 GB) | From RM3,799 | About 10 years | Worth it only as a new main computer; hosting is then a bonus |

Ringgit conversions are rough estimates.

### Before buying a mini PC

1. Price clearly below a new N100 or N150.
2. SSD size: 256 GB is fine, 512 GB is nicer. If used, ask about SSD wear.
3. Has an ethernet port. Use a cable rather than Wi-Fi.
4. BIOS option to power on after a power cut, usually called "Restore on AC power loss".
5. New or refurbished, and the seller's warranty.

### Setting it up

Install Ubuntu Server LTS with no desktop, then Docker and Tailscale. Copy the Compose files over. It's the same setup as a VPS, so moving to one later needs no changes.

## Sources

- [Hetzner price adjustment](https://docs.hetzner.com/general/infrastructure-and-availability/price-adjustment/)
- [Hetzner cloud server price increases (Northflank)](https://northflank.com/blog/hetzner-cloud-server-price-increases)
- [Hetzner cost-optimised plans (Bitdoze)](https://www.bitdoze.com/hetzner-cloud-cost-optimized-plans/)
- [Amazon Lightsail pricing (Japanese)](https://aws.amazon.com/jp/lightsail/pricing/)
- [Amazon Lightsail pricing (English)](https://aws.amazon.com/lightsail/pricing/)
- [Understanding OCI Always Free compute](https://oracommit.blogspot.com/2026/02/understanding-oci-always-free-compute.html)
- [Oracle Always Free tier cut 2026](https://braindetox.kr/en/posts/oracle_always_free_tier_reduced_2026.html)
- [Oracle free tier changes 2026](https://terminalbytes.com/oracle-cloud-free-tier-changes-2026)
- [Tailscale: sharing a machine](https://tailscale.com/kb/1084/sharing)
- [Mac mini 2026 Malaysia prices (Malay Mail)](https://www.malaymail.com/news/tech-gadgets/2026/08/26/mac-mini-2026-malaysia-m6-and-m5-pro-priced-from-rm3799/232666)
- [Mac mini entry model discontinued (TechNave)](https://technave.com/gadget/Mac-mini-now-starts-at-RM3349-after-entry-model-discontinued-46473.html)
- [Mini PC prices roundup (ComputingForGeeks)](https://computingforgeeks.com/mini-pc-prices/)
