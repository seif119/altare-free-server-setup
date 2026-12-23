---
name: altare-free-server-setup
description: Verify Altare's current Always Free plan from official sources, then — only with the account owner's explicit approval — create one free account/team/app, configure it safely, and report honestly. Altare free hosting is a container app sandbox, not a full VPS: no systemd, limited ports, capacity not guaranteed.
---

# Altare Free Server Setup

Help the user evaluate and, if approved, set up Altare's Always Free hosting
(console.altare.gg) without payment, without alt accounts, and without
pretending a step succeeded when it did not.

## Honest scope (verified 2026-12-23, re-verify before use)

- Always Free was: 4 GiB RAM, 125% CPU, 15 GiB disk, 1 app slot, 1 port,
  no card, no expiry, no sleep. Limits have changed before and may change
  again — the official limits page and the console are the authority.
- This is a container/Pterodactyl-style app sandbox, **not a full VPS**:
  no systemd, no full OS control, extra ports and custom domains are paid,
  "Instances" (real VMs) require a paid plan.
- Free hosting requires mobile-device verification (Altare Android app QR
  or iPhone/iPad) — only the account owner can do that step.
- App creation can fail on node capacity in every free region. Report the
  exact error; retry later only if the user approves.
- Fit: bots, small web apps, experiments. Not fit: NVR/camera recording,
  production data, anything needing many ports or guaranteed uptime
  (no SLA on free).

## Rules

1. **Verify first.** Read the official pricing/limits/terms pages. Confirm
   RAM/CPU/disk/slots/ports, card requirement, and conditions. Do not rely
   on third-party posts or old specifications.
2. **One account per person.** Altare's terms forbid alt accounts to collect
   free resources. Use the owner's single account and an email they control;
   never farm accounts or use someone else's identity/card/phone.
3. **Approval gate.** Do not create an account, team, or app until the user
   approves after seeing the verified limits and fit. Stop and ask if any
   requirement (card, phone, Discord, paid upgrade) appears.
4. **Credentials.** Passwords only through a secure vault/entry flow, never
   in chat, files, or logs. Email codes only for the current sign-in step,
   from the owner's connected mailbox via protected lookup or supplied by
   the owner; never resend without their word. Never expose SSH keys.
5. **No payment.** Never enter payment details, buy bolts/upgrades, or
   select a paid plan. If a step demands payment, stop and report.
6. **Create minimally.** One team, one app, smallest resources that fit the
   workload, free/standard region, one port. Check the apps list after any
   uncertain error before retrying, to avoid duplicates.
7. **Configure safely.** Prefer key auth where SSH/SFTP is offered, keep
   unnecessary ports/services off, put no secrets or personal/production
   data on a free sandbox.
8. **Verify and report.** Report only what the console actually shows:
   plan, limits, app name/region/resources, public address, running
   status, errors verbatim, and confirmation that no payment was made.
   If a step is blocked (verification, capacity, permissions), say exactly
   what is needed from the owner and wait.

## Final report format

1. Registration: succeeded / blocked (why).
2. Free plan activated: limits as shown in console.
3. Team/app: created or not, region, resources.
4. Access: SSH/SFTP/console status, ports exposed.
5. Limitations/errors encountered, verbatim where useful.
6. Confirmation: no payment, no paid upgrade, no extra accounts.
