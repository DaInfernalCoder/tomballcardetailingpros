# GMB handoff — Tomball Mobile Car Detailing Pros

## Outcome
Launch Tomball Mobile Car Detailing Pros (planned on gmbreview.shop/map) with its website, scheduler booking page, GMB pack and Make queue entry.

## Confirmed
- Service: Mobile Car Detailing, Tomball, Texas
- Domain: `tomballcardetailingpros.us` (Spaceship, 1 year, auto-renew off, registered 2026-11-29, `.us` WHOIS public)
- Phone: `+1 346-646-3787` (GHL, routed to IVR `sumit- mobile car detailing`)
- Address: `1225 Alma St, Tomball, TX 77375`
- Booking: https://tomballcardetailingpros.us/scheduling (Worker `gmb-scheduler`)
- Cloudflare zone: nameservers hasslo/vivienne.ns.cloudflare.com saved at Spaceship
- Site source: cloned from live repo `DaInfernalCoder/richmondcardetailingco`; Worker `tomballcardetailingpros`; repo `DaInfernalCoder/tomballcardetailingpros`

## Truth constraints
Stock imagery is illustrative, not this business's work. No reviews, certifications or customer counts.

## Tasks
- [x] Domain registered, zone created, nameservers saved
- [x] Phone bought + IVR trigger
- [x] Site built from live family
- [x] Repo pushed + Actions deploy
- [x] Custom domains attached
- [x] Scheduler entry + routes + deploy
- [x] GMB pack (GMB-INFO.txt, logo, covers, photos, SOURCES.txt)
- [x] Review Kit addresses + Make queue

- [ ] Mailbox info@ (run `_GMB Operations/mailbox-setup/finish-mailboxes-2026-11-29.sh`), then paste sheet D49:D52
- [ ] Google profile: pick account in /make → Mark completed → paste Maps link (worker activates)

## State (2026-11-29)
Custom domain, HTTPS, www→apex 308 and /scheduling verified live 2026-11-29.
Fallback: https://tomballcardetailingpros.sumit-gmb-sites.workers.dev
Make queue: pending, unassigned; sheet Car Detailing tab synced. Scheduler + server sync updated (mailbox password pending).

## Next action
Owner runs the mailbox script; then create the GBP from GMB-INFO.txt and finish in /make.
