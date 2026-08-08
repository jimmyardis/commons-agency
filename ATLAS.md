# ATLAS — The Commons Agency (website)

## Meta
| Field | Value |
| --- | --- |
| Last Active | 2026-08-08 |
| Status | shipping |
| Repo | jimmyardis/commons-agency (public) |
| Live (staging) | https://jimmyardis.github.io/commons-agency/ |
| Live (production) | https://commonsagency.co — still on old Namecheap host, DNS not yet cut over |
| Local | /home/wner/commons-agency/ |

## Current State
Full static rebuild of the Commons Agency site, moved off Namecheap cPanel to
GitHub Pages. Five pages (home, software, environmental review, compliance data,
about) built on a conservative navy/brass design system matching the CDBG-DR
Navigator palette. The HUD compliance software is the centrepiece, positioned
above the services fold. All services copy, pricing, and the Hardin philosophy
passage were carried over from the old site; four typos on the old homepage were
fixed. Logo was recovered from the old host and rebuilt as transparent PNGs.
Deployed and verified live at the github.io URL — commonsagency.co still resolves
to the old Namecheap site until DNS is cut over.

## Next Action
Jimmy fills in the two stubbed sections — client case studies and the principal
biography — per CASE-STUDIES-TODO.md, then the DNS cutover at Namecheap.

## Blockers
- `hello@commonsagency.co` is published across the new site and the CDBG-DR
  Navigator but currently hard-bounces. Namecheap cPanel → Email → Forwarders,
  pointing at jimmy.ardis@gmail.com, unblocks it. Jimmy owns this.
- Case studies and bio cannot be written without Jimmy's actual client history
  and credentials.

## Open Questions
- Business address — "Columbia, South Carolina" was inferred, not confirmed.
- Is the "50 states" claim capability or history? Reads as the former now.
- Keep the "delivered in two weeks" turnaround commitment on the data page?
- Should the site carry SDVOSB / SAM.gov registration status?

## Session Log

### 2026-08-08
- Located the lost site: commonsagency.co (`.co`, not `.com`), on Namecheap
  shared hosting with cPanel/LiteSpeed — not GitHub, which is why Jimmy
  couldn't find the account. Found via Claude prompt history after DNS and
  GitHub searches came up empty.
- Verified `hello@commonsagency.co` hard-bounces via SMTP RCPT probe against
  `mx1-hosting.jellyfish.systems` — the published contact address has been
  undeliverable the whole time the site has been up.
- Rebuilt the site from scratch: 5 pages, new design system, HUD software
  promoted to centrepiece per Jimmy's direction. Deployed to GitHub Pages.
- Decision: client case studies and principal bio left unwritten rather than
  approximated — inventing engagements or credentials on a professional
  services site is not a recoverable mistake. Stubbed with comment blocks and
  documented in CASE-STUDIES-TODO.md.
- Decision: no identifiable people in the photography (implies staff/clients
  that don't exist) and no out-of-region landmarks. Rejected several stock
  candidates on this basis, including one that turned out to be a photograph
  of President Obama.
- Old site content preserved verbatim where it was good — pricing, service
  lists, the Garrett Hardin passage.
