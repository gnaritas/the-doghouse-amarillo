# DEPLOY — the-doghouse-amarillo (card t_b5c0761e, built 2026-12-27)

## Service
- Repo: git@github.com:gnaritas/the-doghouse-amarillo.git (public)
- Railpack node pin: railpack.json present (staticfile-trap guard)
- Railway: fleet-2 `onsmalltalk-fleet-2` project 604a72a9-09eb-4169-920d-e64619651640
- Service: the-doghouse-amarillo, id 08b29950-3601-4311-8e58-673cee3bbb99 (created via workspace-token GraphQL serviceCreate, 12-27)
- Origin: https://the-doghouse-amarillo-demo.up.railway.app (domain id 3a19d959-7e65-4f89-b74f-491266f03a59, renamed from -production)
- Client host: https://the-doghouse-amarillo.onsmalltalk.com (wildcard-router map commit b6e00c2, router deploy f1b18447, healthz mapped:186)
- Brevo relay: BREVO_API_KEY set via variable set (auto-redeploy), forms POST /contact → 303 /thanks (502 on relay error); deploy proof POST 303
- lane.db: deploys + services rows via sites_agency_state.py; export + verify IDENTICAL rc=0; shop_tz America/Chicago seeded (source: 213 SW 7th Ave address)

## Deploys (all SUCCESS)
- e3e190de initial up; ed5df725 var-triggered (BREVO); 19887d7a photos-first inject (4 photos); 7c5f25ba CSS fix (heroline bigcta)

## Proofs
- _verify.py PASS (11 pages, identical NAP footer, sitemap all-core, max 15.8KB pre-photos)
- Render sweep x2: sweep1 22 shots DOM-gate PASS; sweep2 (post-fix) 22 shots DOM-gate PASS
- Vision: 6 calls — desktop sheet 2 flags REJECTED (casa-prime short-page cream-band capture artifact; DOM probe: scrollHeight floored at innerHeight, footer last child, 0 elements past footer); mobile sheet 1 REAL defect FIXED (`.heroline a` 0,1,1 outranked `.bigcta` 0,1,0 → mustard-on-mustard invisible buttons on /breakfast + /visit; scoped rule `.heroline a.bigcta{color:var(--ink)}`; post-fix sheet ALL-BUTTONS-READABLE); sheet_rest CLEAN
- Photos: GBP harvest 10/10 (shop_photos.py canonical dropped 7 PNGs — JPEG-only magic gate; scratch copy patched to accept PNG, sidecar precedent), attribution gate clean (detail_name "The DogHouse Food Truck", addr 213 SW 7th Ave), vision x10 contact sheet: injected 5/1/2/10 (truck wrap, fries+logo, SIGNATURE DOGS menu board, loaded-dog close-up); EXCLUDED 4/8/9 (BROKEN SPOKE LOUNGE venue signage dominates — same-truck-at-a-venue class, not a rebrand); recompressed q52 all ≤150KB (380KB total)
- Live host: 11 pages 200, /nope 404, healthz ok + x-robots-tag, /open pixel 43B GIF, contact POST 303, wildcard subdomain full parity (strict curl, cert clean)
- og.png 1200x630 vision-checked clean

## Send seat
- Seat card: "Send: The Doghouse — t1 pitch (v7, founder bundle, opening-window)" — parked SCHEDULED_UNTIL=2027-01-04T07:30:00-06:00 (opening day, America/Chicago in-window; tz_gate stamp)
- Draft: sites/the-doghouse-amarillo/PITCH_BODY.md (108 core words, 2 links); envelope _pitch_the-doghouse-amarillo.envelope.json
- Recipient: thedoghousetrailer806@gmail.com (FB Page intro self-published, card re-verify 2026-12-27; registry FLIP L34711)
- Founder bundle: plink_1Ub6jJLvO6Vx44saHD4Vb037 → https://buy.stripe.com/14A14ockBahRdfIcb93ks09
- Token: the-doghouse-amarillo-t1 (utm both links + client_reference_id + open pixel)
- Script: clone _pitch_bad-larrys-austin.send.py hardened lineage at seat wake (envelope resume, registry recheck w/ type coercion, inline tz gate, photos gate in code, owner-stem liveness, utm 404-body trap, IMAP readback identity fields, events mirror retry x8,ORTAYA flip-resolution guard); gmail MX check must accept gmail-smtp-in token
- PITCHED line on state card ONLY at actual send (seat duty)
