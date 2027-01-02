# Glossary

**Admission clock.** The station's own clock at the moment it admits a record
to the log. Every time-bounded rule (settlement windows, voting windows,
dispute windows) is anchored on it, never on the time a phone wrote into the
record, because phones' clocks may be wrong or lying.

**Appeal.** A request, by the side a ruling went against, that the established
members overturn a jury's ruling. The ruling stands unless enough of them vote
against it.

**Bootstrap grace.** The state of a community with fewer than three
established members. During grace the electorate and jury pool are the
founders plus whoever is established. It ends when a third member is
established, and returns if the count falls below three again.

**Bundle.** Signed records packaged for the station. Over paper, a file, radio
or text message it travels as a sealed delivery.

**Centicommon.** One hundredth of a Common. Every amount in the software is a
whole number of centicommons; there are no fractions or floats anywhere in a
signed record.

**Ceremony fingerprint.** A 16-character code (`XXXX-XXXX-XXXX-XXXX`)
derived from a recovery or boot request, shown on the requester's screen and
on every holder's screen. Read aloud and matched between people before a
holder contributes, because the request itself carries no proof of who is
asking. Phone apps older than version 1.1 show a shorter code that does not
match.

**Charter.** A community's founding document: its id, principles, guaranteed
rights, and founders, signed by the founders. Amendments chain to the version
they replace.

**Common.** The mutual-credit unit every community trades in. Created only by
one member paying another; the community's balances always sum to zero.

**Community.** The social entity: one station plus the members whose devices
pair with it. In protocol documents this word is preferred over "station" for
the entity, to keep it distinct from the software.

**Courier.** Anyone who physically carries records between a cut-off member
and the station. Cannot change what they carry, and cannot read a delivery or a
receipt. Can read a voucher, a payment note, a certificate card or a recovery
piece.

**Debt floor.** The lowest balance a member may sign themselves down to. The
default is 20 Commons in debt. Counts settled balance plus pending signed
debits.

**Delivery.** One member's signed records, sealed so that only the station
they are addressed to can open them, on paper, in a file, over radio or by
text. The receipt that comes back is sealed to the member.

**Dispute.** A signed record contesting a confirmed payment inside its
settlement window. Freezes settlement of that payment until a jury or a
community vote decides it, or it lapses. Only the people in it can see it.

**Emergency.** A supermajority-declared state that compresses the voting
window for emergency-kind proposals to 24 hours, freezes the Charter, pins the
electorate, and changes nothing else. Self-expiring. Members [cannot declare
one today](../organizers/emergencies.md#what-works-today).

**Equivocation.** Records signed by one member that break a promise others
relied on: a headroom certificate spent past its limit offline, or past what its
return declared. Provable from the log;
costs the member their entire standing and opens a jury case. Every member can
see the case, and only the people in it can see the proof.

**Established member.** A member whose computed standing is at least 2.0 and
whose identity is anchored by vouches. The electorate and the jury pool.

**Fails open.** The property that every dispute and governance path ends by
itself if nobody acts in time, and changes nothing by doing so: the payment, or
the jury's ruling, takes effect. Nothing can be frozen forever by inaction.

**Fake.** A key the operator ends as not a real, separate person. Its vouches
are void, and each member who vouched for it loses standing until the key is
enrolled again.

**Federation.** Connection between communities: shared reputation, treaties,
cross-community trade. Planned for Phase 3; not built.

**Headroom certificate.** A station-signed reservation of part of a member's
credit headroom, requested while connected, so that a later offline payment
against it is accepted on arrival. Capped, time-limited, returnable. A payment
against one takes no number in the payer's sequence of records, and the
receiver can deliver it.

**Jury.** Three rulings on a dispute or an equivocation case, from members
called in an order drawn by lot. Two that agree decide.

**Log.** The hash-chained, signed, append-only record of everything that has
happened in a community. The single source of truth: balances, standing,
tallies, and every other view are derived from it by replay.

**Operator.** The person who runs the station computer.

**Organizer.** A founder or steward of a community. Not a software role.

**Outbox.** The chained queue of records a member's device has signed but
which have not yet been delivered to the station. Today the command-line
wallet keeps one; the phone app does not.

**Pairing.** The in-person ceremony by which a member's device and the
station establish that they are talking to each other, by comparing a
10-character code aloud; the operator then types the device's code to confirm.
The code is new for every pairing. The security boundary of the transport.

**Payment note.** One signed payment without a certificate, written to a file
or QR code so that the receiver can confirm it without the station. It is not a
voucher and promises nothing: the receiver is paid only if the payment reaches
the station and the payer has the credit.

**Proposal.** A signed motion to the electorate: an ordinary statute, a
Charter amendment, or an emergency measure. Co-signed, then voted on, then
tallied from the log. [Not every kind can be started
today](../organizers/how-decisions-get-made.md#who-can-start-a-proposal-today).

**Receipt.** The station's signed answer to a delivered record, saying whether
it was admitted, was already known, or was refused and why. It shows no names
or amounts.

**Recovery circle.** The 3 to 7 members who each hold one sealed shard of a
member's key; any three rebuild it on a new device.

**Replica.** An optional second station that pulls the writer's records for
audit or off-site backup. It is not an exact copy of the writer's log. Admits
nothing, so it can never fork the community. Not a failover.

**Sealed envelope.** The per-message encryption and signature between a
member's device and the station, so the plain-HTTP transport needs no TLS
and the pairing-code comparison is the only trust step.

**Retiring and revoking a key.** The operator's two ways to end an
enrollment. Retiring is for a lost phone, a stolen one someone else can open, a
departure or a death: the vouches that already count stand. Revoking a fake
voids them, and costs standing to whoever vouched for the key.

**Settlement window.** The delay between a payment being confirmed and the
balances moving: 24 hours for Tier 1, 48 hours for Tier 2. Doubles as the
window in which it can be contested.

**Shamir's secret sharing.** The scheme behind every shard on this site: a
secret is split into N pieces such that any K rebuild it exactly and any K−1
reveal nothing, by the mathematics rather than by policy. The project uses its
own implementation (ADR-0004). Member circles use K = 3; the station's key
and its encrypted volume use an operator-chosen threshold.

**Shard.** One piece of a key split with Shamir's secret sharing, sealed to
the holder it is handed to. A threshold of shards rebuilds the key; fewer
reveal nothing. Used for member circles, station key recovery, and the
encrypted at-rest volume.

**Sortition.** Selection by lot. Members are called to a jury in an order drawn
by lot, weighted by standing and derived from the log.

**Standing.** The reputation score computed for every member from the log by
one formula that no community can tune. Never stored authoritatively; every
copy is a cache.

**Station.** The software: the daemon that holds a community's wallet and
log, runs settlement, and serves the phones and the command-line client.
Also, loosely, the computer it runs on.

**Statute.** An ordinary community rule, passed by the normal proposal
process. May not contradict the Charter.

**Tier.** A payment's size class, which sets its settlement window and what
the confirmer must stake. Tier 1 and Tier 2 are served today; Tier 3 (50
Commons and up) is refused rather than shrunk.

**Volume master key.** The key of the encrypted at-rest container, split
among member holders and never written to disk; rebuilt at every boot by the
unlock ceremony.

**Voucher.** What a payer hands the receiver with a certificate payment: the
signed payment and the certificate, which is what the receiver needs to check
it offline. It holds no other payment and is not sealed. Handing it over is
paying.

**Vouch.** A signed attestation by one member that another member's key
belongs to a real, known person. Feeds standing and identity anchoring, and
costs its giver standing if the key is later ended as a fake. A vouch from
someone without enough standing waits and starts by itself; one given before
both members had joined never counts.

**Write allowance.** How much a station will store for one member: by default
4 MiB at once, and 1 MiB back each day. Records with a deadline are still taken
when it is used up. See [A daily limit on what you
send](../members/index.md#a-daily-limit-on-what-you-send).

**Writer.** The one station per community that owns and appends to the log.
