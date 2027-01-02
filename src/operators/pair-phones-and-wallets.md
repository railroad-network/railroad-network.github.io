# Pair phones and wallets

Pairing is a short in-person ceremony between a member and you. It proves to
the phone that it is talking to the real station, and to the station that
this phone is welcome. **The code comparison is the actual security boundary**
of the whole system, so do it face to face, reading the code aloud.

The code is 10 characters, written `XXXXX-XXXXX`, and it is new every time
someone pairs. You confirm by typing the code the member's device shows; the
station checks it against its own and refuses a mismatch.

## A phone

No app file is published yet. Until one is, pair members with the [command-line
wallet](#a-computer-instead-of-a-phone). A published file is on the `mobile`
repo's releases page, and the [sideload
guide](https://github.com/railroad-network/mobile/blob/main/SIDELOAD.md#check-a-file-you-were-handed)
says how to check it before you hand it out.

**On the phone.** After creating a wallet, the member taps **Join your
community**. The station appears by name, or they tap *Add by address* and
type the station's IP and port 7500. They unlock; the phone shows a
**10-character code** (`XXXXX-XXXXX`).

**On the station:**

```sh
station pair-mobile
```

lists the pending requests, newest first, each with a code and the phone's
`rrn1…` address. It shows the newest 50. You can still confirm a phone that is
not listed, with its address and code.

**Together.** Compare the code on the phone with the one the station printed.
If, and only if, they match, type the code **as the phone shows it** (case
and the hyphen do not matter):

```sh
station pair-mobile <the-phone's-rrn1-address> --code <the-code-on-the-phone>
```

The station refuses a code that does not match the request from that address,
so a request someone else planted under another address cannot be confirmed by
mistake.

and the member confirms on their phone. The phone now syncs, receives push
updates, and can transact.

> **If the codes do not match, refuse.** Something on the network answered in
> the station's place. Find out what before pairing anyone.

**If the key was ended before** (retired or revoked), the pending list says so,
and `pair-mobile` says how and when and asks before it enrolls the key again.
`station enroll` asks the same. **Say no unless you know why it ended and that
nobody else holds the key.** Enrolling it again lets every copy back in. The
member can start a new key instead. In a script, `--yes` answers the question.
For a retired key with Commons still on it, there is [a pairing for its money
only](#commons-left-on-a-retired-key).

Housekeeping over the community's life:

```sh
station list-mobiles          # who is paired
station unpair <rrn1-addr>    # disconnect a phone; the member stays enrolled
```

A member can also forget your station in the app, under **Settings → Station
pairing → Unpair**.
That changes only their phone, so run `station unpair` as well. When they forget
their last station, the app turns background sync off and deletes the second
copy of their key.

## When a phone is lost or a member leaves

Unpairing removes a phone or laptop from the station, so it can no longer sync,
vouch, or rule or vote on a dispute. It leaves the key **enrolled**: the key
keeps its vote, and records it signs are still taken from paper or radio, on the
member's credit.

**For a stolen phone or laptop**, or a lost one somebody may have found, unpair
it first, at once. Then, before anyone recovers anything, ask: **can someone
else open that wallet?** Treat it as yes if they may know or guess the
passphrase, if the app or wallet was open when it was taken, or if you are not
sure. With **Sync while the app is closed** on, a phone also holds a copy of the
key that needs no passphrase, so a thief able to get past the phone's lock or
break into it counts as yes.

- **No, and the member can rebuild the key** from their recovery circle, an
  export, or a laptop backup: they
  [recover](../members/keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen)
  and pair again, keeping their address, balance, and standing. From a laptop,
  first make sure everything the old one signed has reached the station. A
  payment still on paper or radio can be made again from the new laptop, and
  then paid twice.
- **Yes, or the key cannot be rebuilt:** end its enrollment, and have the
  member start with a new key. Do not pair a recovered copy of a key someone
  else can open. Pairing is by key, so their copy is accepted again too.

Until the enrollment ends, a thief who has the key can pay down to the debt
floor in the member's name, and propose, co-sign, and vote.

To end an enrollment, unpair first, then say which of two endings you mean:

```sh
station enroll --list                       # who is enrolled and established, and whose vouch anchors each
station enroll <rrn1-addr> --retire-key     # a real person's finished key
station enroll <rrn1-addr> --revoke-fake    # not a real, separate person
```

| | `--retire-key` | `--revoke-fake` |
| --- | --- | --- |
| Use it for | A lost phone that cannot be recovered, a stolen one someone else can open, someone who left, someone who died | A fake, or a second key for one person |
| The ended key | Spends only what it holds, vouches for nobody, joins no electorate or jury pool drawn afterwards, and has nothing on offer in the marketplace | The same |
| The people it vouched for | **Keep their place** | Lose it, unless another vouch holds them |
| The people who vouched for it | Lose nothing | **Lose standing** |

Both show what would change and then ask: the vouches the key gave in the last
30 days, who would stop being established or be held to the newcomer limit
again, how many of its vouches have not started yet, how many established
members remain, whether the founders would hold the vote again, and which open
proposals the key can still vote on. Read the list of vouches. A retirement
leaves those that count standing, including one a thief made; only
`--revoke-fake` voids it, and it voids all the others too.

**The ending takes the key off the market.** Its listings leave browse and
search. Nobody can start an inquiry or a regular service with it, say yes to one,
or publish under it. Enrolling the key again brings back every listing that has
not closed or expired meanwhile.

Before it asks, the command also names the listings, the members with a payment
to the key still waiting for a yes, and the other side of each running service.
**The station tells none of them.** Note the names and tell them yourself.

A vouch that has **not started to count** does not start after either ending,
unless you enroll a retired key again. Have someone else vouch for those people.

`--revoke-fake` is your statement, on the community's history, that the key is
not a real, separate person. Use it only when that is what you mean.

**`--revoke-fake` costs everyone who vouched for the key.** Each loses what
those vouches earned, and 0.50 of attestation accuracy, which is what one upheld
dispute costs. A vouch that had not started to count costs the same. The command
lists them and marks who stops being established.

- **Do not end a fake just before a vote opens** unless it cannot wait. In a
  young community one ending can take the vote from several members and
  founders, usually for a week or two, and a vote opened meanwhile goes on
  without them. Waiting has a price too: a vote that opens first counts the
  fake.
- **A member cannot have themselves declared a fake.** Somebody who wants to
  leave, or says they should not have joined, is retired. Their asking is no
  evidence, and their vouchers would pay for it.
- **If you were wrong, enroll the same key again** (`station enroll <address>`).
  The cost ends. The vouches the revocation voided do not come back, so members
  vouch again.
- **Tell the members it charges,** and why. Nothing else tells them.
- **This is a large power in one pair of hands.** The history shows the key,
  that it was ended as a fake, and when. It holds no reason and no evidence.
  Members have no appeal in the app: they can ask you, and you can enroll the
  key again. Agree with your organizers how you decide a key is a fake before
  you need to. See [Ending a key as a
  fake](../organizers/how-decisions-get-made.md#ending-a-key-as-a-fake).

The rule is
[ADR-0051](https://github.com/railroad-network/station/blob/main/docs/adr/0051-vouching-for-a-fake-costs-standing.md).

**What neither ending takes away:**

- **The key can still be paid.** The station still takes a new payment to it, and
  the key can still confirm a payment that waits for it.
- A vote already open keeps its voters, so the key can still vote on it, and a
  ballot already cast counts.
- A dispute already open keeps its jury order, so the key can still be called.
- An emergency in force keeps the voters it started with.
- While the founders hold the vote, a founder named in the Charter keeps their
  seat. If a founder's phone is stolen, tell the others at once.
- The key keeps what it holds, including anything paid to it later, and
  certificates already issued to it are still honored. A thief who has the key
  can still spend both.
- A thief can still contest or answer a dispute over its payments.
- A recurring contract is not ended. Where the ended key pays, a charge is
  taken only while it holds enough. Where it is paid, the other member keeps
  paying until they end the contract.

### Commons left on a retired key

What a retired key held stays on it, and only a holder of the key can move it.
If the member later rebuilds the key, let them pay it out without enrolling it
again. Enrolling it would give every copy its credit and its vouches back.

**Check first.** Do this only for the person the key belonged to, known to you,
in front of you, with the code on their own device. Having the key proves
nothing. A thief with a copy has it too, and would see the balance and payments
and could take the money. If a thief may have a copy, do not wait: they can
still pay it out by paper.

1. The member rebuilds the old wallet and runs `pair` from it. Their steps are
   under [Commons left on a retired
   key](../members/keep-your-keys-safe.md#commons-left-on-a-retired-key).
2. Confirm the code, with `--money-only`. Their wallet prints the command
   without it, and says under it to add it. This command says what the pairing
   allows and asks:

   ```sh
   station pair-mobile <old-rrn1-addr> --code <code> --money-only
   ```

3. When they have paid their new key and confirmed it, end the pairing:

   ```sh
   station unpair <old-rrn1-addr>
   ```

The paired device sees the key's balance and payments and can send payments of
what it holds. It cannot accept a payment or say no to one, vouch, vote, dispute, use the market,
spend a certificate or go below zero. The key stays retired, and `station
list-mobiles` marks the pairing `money only`. It is refused for a key revoked as
a fake: if that was a mistake, enroll the key again.

A payment for more than what is free is refused whole, as `not-enrolled`. A
payment the key signed holds its amount until it settles or is cancelled, or
runs out if nobody confirms it. An offline spending certificate holds its
unspent part for 21 days from the day it was issued, by default, though it
expires sooner. They pay less, or wait and pay again. If they have to wait,
unpair the key meanwhile and pair it again later. Do not enroll the key to get
round it.

### Contracts with someone you removed

When you end a member's enrollment, or a proven equivocation stands against
them, the other side of each of their recurring contracts may end it **at once,
with no notice and no fee**. Nothing ends by itself, and the station tells
nobody, so tell the other side. The command that ends an enrollment names them.

They end it the usual way: the end button on the phone, or, for a contract the
station's own wallet is in, `rrn terminate-contract <contract-id>`.
`rrn show-contract` says `may_leave_at_once` when that applies, and the phone
app says so on the contract.

The removed person cannot stop their own charges. An unpaired phone can send
nothing, and one still paired gives notice and pays the fee as before. A buyer
whose enrollment you ended is charged only from the Commons they hold. A buyer
with a proven equivocation is still enrolled, so they can be charged down to the
debt floor. You cannot end a contract between two other members.

Unpairing alone changes nothing here. A contract someone left this way stays
ended if you enroll the person again, or if a jury later overturns the case.

**Write down each key you unpair or end, with the date, somewhere off the
station.** [A restore brings them
back](backups-and-key-recovery.md#after-a-restore), and on a new machine the
station cannot tell you which they were.

**After ending an enrollment, tell people.** Members should stop paying the old
address, because the station does not stop them. The other side of each of its
contracts can [leave at
once](#contracts-with-someone-you-removed). If the member held recovery pieces for
others (a member's key, the station key, the encrypted volume), tell those
owners to set up their circles again: the member no longer has the piece, and a
thief who opens the wallet does.

If you revoke a fake while a vote is open, tell your organizers straight away.
The [operator runbook](https://github.com/railroad-network/station/blob/main/docs/community-setup.md)
says what to do about the vote. The rule is
[ADR-0049](https://github.com/railroad-network/station/blob/main/docs/adr/0049-a-lost-key-is-retired-not-revoked.md).

A member who starts again with a new key pairs it like anyone else. Someone has
to vouch for it again, and that vouch counts once its giver is established. A
founder's new key is not a founder's. Whatever the old key held or owed stays on
it. The new key needs its own recovery circle, or on a laptop its own backup.

## A computer instead of a phone

A member with a laptop and no Android phone can hold their own key with the
built-in `rrn wallet`. Same identity model, driven from a terminal, and unlike
the app it works offline. The member's side of this is
[Using a computer instead of a phone](../members/using-a-computer.md).

**They learn the station's address from you, in person.** The wallet pins
that address, and every station-signed thing it later accepts is checked
against the pin. That hand-off is this path's security boundary, exactly as
the code comparison is for a phone. Read the address to them; do not email it.

On the member's laptop:

```sh
# The wallet asks for its passphrase when it needs it (hidden, never in shell
# history); choose at least 8 characters.
rrn wallet init  --station rrn1<your-station-address>          # prints their new rrn1… address
rrn wallet pair  --url 192.168.4.1:7500                        # shows a 10-character code
```

A script can read the passphrase without echo first, with
`read -rs RRN_WALLET_PASSPHRASE` (bash or zsh) and then `export RRN_WALLET_PASSPHRASE`.
Never type it into a command line or a file.

Confirm the pair exactly as for a phone: compare the code the wallet prints
with what `station pair-mobile` lists, then run
`station pair-mobile <their-rrn1-address> --code <the-code-the-wallet-printed>`. The member
then runs `rrn wallet sync` to pull their nonce, balance, and receipts.

Three things the member must understand:

- **Back up with `rrn wallet backup <folder>`**, not just the key file. The
  outbox and its cursors live beside the key. Restoring means copying that
  folder to the wallet home's path (`~/.railroad/wallet` by default) or
  pointing `--home` at it. Keep the wallet's guard folder out of backups
  ([details](../members/using-a-computer.md#back-up-the-wallet)).
- **One copy is the safe way.** Using two is no offence, but it can refuse
  payments and pay one bill twice. A member who wants to pay while offline keeps
  the wallet on the laptop, not on the phone. See [Use one copy of your
  wallet](../members/using-a-computer.md#use-one-copy-of-your-wallet).
- **Full-disk encryption is their responsibility.** The wallet encrypts its
  key file, but the decrypted key is in memory while a command runs.

After any restore they must reach the station and run `rrn wallet sync` before
signing again, so they do not sign below what the station already holds. A guard kept outside the wallet home
catches a restored, copied, moved or rolled-back home, but not a whole-machine
snapshot rolled back with the guard in it, so do not rely on it. A
certificate does not survive a restore. The restored wallet will not spend
against it, and returning it frees nothing, because the return declares the
whole cap spent. The cap stays reserved, and the certificate counts toward
`cert_max_outstanding`, until its expiry plus the delivery grace and the
clock-skew tolerance
([ADR-0040](https://github.com/railroad-network/station/blob/main/docs/adr/0040-certificate-backed-spends-cannot-be-voided-by-their-signer.md)).
A member who needs a new certificate sooner needs headroom and a certificate
slot that are still free. If `sync` reports that the station has no record of
the key and the home has nothing left to deliver, the member runs
`rrn wallet sync --start-new-chain`. Upgrade the station before the wallets,
because a restored wallet re-anchors only on an answer that names the writer,
which an older station does not give. A restored or lost wallet may not know
about its latest payments, so the member asks the people they paid before paying
them again.

**If the address was wrong, or you move to a new station,** the member does not
need a new wallet. Read the right address to them in person. They run
`rrn wallet station rrn1<your-station-address>`, which keeps their outbox, and
then pair and sync again
([details](../members/using-a-computer.md#if-the-station-address-is-wrong-or-changes)).

## After pairing

Nudge every member through two things in the first week: the recovery circle
once there are a few members to hand shards to, and **Export wallet**
(Settings). Either one rebuilds a member's key on a new phone; see
[Back up and recover your keys](../members/keep-your-keys-safe.md). A lost
phone without either is a lost identity, and helping members avoid that is
operator work too. Then walk the phone through
[Keeping phones in sync](keeping-phones-in-sync.md) before the member leaves.
