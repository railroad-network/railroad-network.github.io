# Security and audits

> **Do not use this with real value.** Not yet.

## Where things stand

Two internal, AI-assisted security reviews of the station and the mobile app
are complete. The October 2026 review found **five High-severity issues in
the station**, and all five are fixed. It found **one High-severity issue in
the mobile app**. Fixes for the rest of its findings are in progress, and each
report gets a dated update as a fix lands. The August 2026 review found **no
High-severity issues**, with a handful of Medium and Low findings concentrated
at the pairing and recovery ceremony surfaces and at platform exposure on the
phone (clipboard, screen capture, keychain accessibility). The full reports,
with each finding's failure scenario and remediation order, are public:

- [Station audit, 2026-10](https://github.com/railroad-network/station/blob/main/docs/security/audit-2026-10.md)
- [Mobile audit, 2026-10](https://github.com/railroad-network/mobile/blob/main/docs/security/audit-2026-10.md)
- [Station audit, 2026-08](https://github.com/railroad-network/station/blob/main/docs/security/audit-2026-08.md)
- [Mobile audit, 2026-08](https://github.com/railroad-network/mobile/blob/main/docs/security/audit-2026-08.md)
- [Phase 2 red-team notes](https://github.com/railroad-network/station/blob/main/docs/security/phase-2-redteam.md)

Both reviews were **code reviews performed by an AI model** operated by the
maintainer. They are not penetration tests and not attestations by a
professional security firm. They were meant to raise the floor, not to clear
the stack for production. An independent professional audit remains warranted
before any deployment where real people depend on this software, and it has
not happened yet.

## The threat model

The project keeps a living, STRIDE-organized threat model that grows with
each component and states plainly what is *not* mitigated:

- [Threat model](https://github.com/railroad-network/station/blob/main/docs/threat-model.md)

Some limitations worth knowing as a user:

- **The phone does not check everything it signs.** Before you accept a payment
  or say no to one, raise or answer a dispute, open an appeal or escalation,
  rule as a juror, cast a ballot, vote, or co-sign, the phone fetches the
  record's signed copy from the station and checks it, and the screen shows
  what that copy says. A founder signs the charter exactly as their screen
  shows it. Asking for a new jury on an equivocation case whose proof you are
  not shown still signs what the station describes. Marketplace steps, such as
  asking about a listing, agreeing, and setting up or ending a contract, are
  signed as the station describes them too. For all of these you trust your
  station's operator. The command-line wallet checks the payment before it
  rules or votes; its `raise`, `respond`, `appeal` and `escalate` sign over the
  id you type without checking the payment. See the [mobile audit,
  2026-10](https://github.com/railroad-network/mobile/blob/main/docs/security/audit-2026-10.md).
- **A compromised phone or station OS is out of scope.** The software
  defends the wire and the disk; it cannot defend against a machine that is
  already someone else's.
- **Members can see some things about each other.** A balance and a payment
  history are private between members. A disputed payment is shown only to the
  people in the dispute. That a member is accused of going past a certificate's
  limit is shown to everyone, and the proof only to the people in the case. A
  goods listing's stock count and standing are visible to all. See
  [What others can see](../members/index.md#what-others-can-see).
- **The operator reads everything,** including how each juror voted. So can
  anyone who hosts a read-replica, and anyone who can open a backup or copy the
  database.
- **A jury can be shopped for by whoever reads the whole log.** Members cannot
  predict a draw. The operator and a replica host can try wordings of a dispute
  until one suits them. Do not host a replica with a member who trades.
- **Carried deliveries and receipts are sealed, with limits.** On paper, in
  files, by radio and by text message, only the station opens a delivery and
  only its member a receipt. There is no forward secrecy: whoever saved them and
  later gets the key can open them. Vouchers, payment notes, certificate cards
  and recovery pieces are not sealed. Radio and SMS still leak metadata: a
  radio has a location and a phone number has an owner. Communities under
  surveillance pressure should prefer paper for sensitive traffic. See
  [Who can read what is carried](../members/when-the-network-is-down.md#who-can-read-what-is-carried).
- **A stolen key acts as its member until its enrollment is ended.** Unpairing
  the phone stops it syncing and vouching, but records it signs are still taken
  from paper or radio. Recovering the same key and pairing it again lets the
  stolen copy back in, so recover it only if nobody else can open the stolen
  wallet. Otherwise retire it. The operator can later pair a retired key for its
  money only, and whoever holds a copy of the key can use that pairing to see
  its balance and payments and pay them out. Vouches that counted before then stand unless the
  operator revokes the whole key as a fake. See
  [When a phone is lost or a member leaves](../operators/pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves).
- **A vouch cannot be taken back.** One given early can start to count weeks
  later without asking its giver, and the operator's list shows nothing of it
  until then. See [Vouch early](../members/vouching-and-standing.md#vouch-early).
- **The operator can take standing from many members at once** by ending a key
  as a fake, which costs everyone who vouched for it. The history shows that it
  was done, not why. There is no appeal in the software, and no member is told.
  See [If you vouch for a
  fake](../members/vouching-and-standing.md#if-you-vouch-for-a-fake-you-lose-standing).
- **A thief's copy of a wallet is not frozen by the software.** Using two copies
  of one key costs no standing, so a stolen key keeps working until the operator
  ends it. The warning about another copy can be missing, and a member who only
  uses paper never gets it. See
  [Use one copy of your wallet](../members/using-a-computer.md#use-one-copy-of-your-wallet).
- **Offline overspending cannot be prevented.** A seller sees one payment and
  the certificate's limit, not what the payer spent elsewhere. Going over the
  limit is recorded against the payer. Payments past the 15th on one
  certificate are refused without a record. See
  [What a seller can and cannot see](../members/when-the-network-is-down.md#what-a-seller-can-and-cannot-see).
- **A restore cannot remember what happened after the backup.** A key shut out
  since then can act again, so a restored station holds members out until the
  operator confirms a list. The station cannot check that confirmation, and on a
  new machine it marks no key. A payment dispute raised after the backup is gone
  too. That is why nothing settles while the station waits, and every waiting
  payment then gets its whole window again. An operator could delay payments by
  restoring again and again, and the history keeps no record of it. A dispute
  already in the backup keeps its own time limits. See [After a
  restore](../operators/backups-and-key-recovery.md#after-a-restore).
- **Ending a key does not stop payments to it.** It takes the key's listings off
  the market, but the key can still be paid and can still confirm a payment that
  waits for it.
- **Whoever holds a backup copy can keep guessing its passphrase,** and a
  threshold of the station's key-recovery holders can open it without one. The
  station's SSH key for a second machine can delete the copies there. See [What protects a
  copy](../operators/backups-and-key-recovery.md#what-protects-a-copy).
- **A member can store only so much, and can ask as often as they like.** Every
  input is size-bounded. By default the station stores 4 MiB at once for each
  member, and 1 MiB more each day.
  Records with a deadline, such as confirmations and votes, are still taken
  past that, each bounded by something else. The operator's own socket is not
  limited, and a restart refills every allowance. Nothing limits how often one
  identity may call the station, so a faulty phone can still keep it busy. At
  pilot scale the pairing gate is the accepted bound on that.
- **The encrypted at-rest profile defends a powered-off station only.** A
  station seized while running has its keys in memory. See
  [Encrypted at rest](../operators/encrypted-at-rest.md).
- **A read replica holds the writer's records. It is not a second source of
  balances.** Its log is not an exact copy of the writer's, and its derived
  views are empty by design, loudly.
- **A replica receives every record on the log.** The writer serves its log
  only to loopback and the addresses listed in `[network] replicas`, but it
  recognizes a replica by its network address, not a key, and the connection
  is not encrypted. Run a replica off your LAN over a VPN or SSH tunnel.

## Reporting a vulnerability

Please do not open a public issue for a security problem. See the
[security policy](https://github.com/railroad-network/station/blob/main/SECURITY.md)
in the `station` repo for how to reach the maintainers privately.
