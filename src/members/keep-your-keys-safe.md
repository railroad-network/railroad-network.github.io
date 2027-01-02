# Back up and recover your keys

Your identity is a key on your phone. Your balance, your standing, your
history, and your vote all hang off it. There is no "forgot password" link,
because there is no company holding a copy. This page walks through, step by
step, what the app gives you instead: a passphrase, a **recovery circle** of
friends who each hold a sealed piece of your key, and an export you can carry
to another device.

> **Both backups work end to end.** A recovery circle rebuilds your key on a
> new phone or laptop from your holders; an export restores it from a file you
> kept. Set up the circle in your first weeks and do the export too. Neither
> can be set up *after* the phone is gone.

## What you are protecting

Two things, and they are different:

- **Your key.** Generated on your phone when you created the wallet. It is
  your identity. Lose every copy and the identity is gone.
- **Your passphrase.** Encrypts the key on the phone. You enter it every time
  you open the app, and the app locks again whenever you leave it. Fingerprint
  or face unlock, if you turn it on, is a second
  lock in front of the wallet, not a replacement. **With it on, removing your
  phone's screen lock leaves the app unable to open the wallet on that phone.**
  You would have to [restore it](#if-your-phone-will-not-open-your-wallet) from
  your circle or an export, so make one first. To remove the screen lock safely,
  first turn off **Require biometrics to unlock** in the app's Settings.

What you were typing when the app locked is kept. After you unlock, open the
same screen again to find it: a payment, a question or message about a listing, a
new listing, a vouch, a dispute or an answer to one, or a proposal. Changes to a
listing you already published are not kept. Nothing typed is saved on the phone,
so it is gone if you close the app or the phone closes it. A payment that may
have gone through comes back with that warning. Check it before you send again.

A backup here means a second way to get the **key** back. Nothing on this
page backs up the passphrase. Write it down, on paper, and keep it somewhere
that is not your phone.

## The idea behind the circle

The app splits your key into pieces, called **shards**, and hands one to each
of several people you trust. The scheme is called **Shamir's secret sharing**,
and it has one property worth understanding: any **three** shards, brought
together, rebuild the key exactly, and any **two** reveal nothing at all. Not
a little. Nothing. Two holders colluding learn as much about your key as two
strangers, because of the mathematics, not because of a server or a rule.

Some facts about how the app does it:

- The split happens **on your phone, offline**. Nothing is uploaded.
- The threshold is fixed at **3**. You choose between **3 and 7** holders; the
  app recommends 5.
- Each shard is **sealed to its holder** before it leaves your phone. A photo
  of the QR code is useless to anyone but that holder, and even that holder
  has only one piece.
- Holders cannot act alone, cannot see your key, and cannot combine pieces
  without you asking them to.

The project wrote its own implementation of the scheme rather than depend on
a library. The reasoning is in
[ADR-0004](https://github.com/railroad-network/station/blob/main/docs/adr/0004-own-shamir-implementation.md).

## Walkthrough: set up your recovery circle

Do this in the first week or two, once there are a few members you trust. It
takes fifteen minutes and needs your holders in the room.

**Before you start.** Pick your holders. Each must already have the app and a
wallet, and each needs to be physically present, one at a time. See
[Choosing holders](#choosing-holders) below.

1. **Open the setup.** On the Home screen the app nudges you with **Protect
   your account** and a **Set up recovery** button. Later, it is under
   Settings → **Social recovery**.
2. **Confirm it's you.** Enter your passphrase. The app needs the key
   unlocked to split it.
3. **Read the intro.** "Your circle holds the key" explains the three
   promises: any 3 can bring you back, no single one can, and nothing is
   uploaded. Tap **Choose my circle**.
4. **Choose your circle.** Add each holder by scanning the address QR from
   their app (Settings → Your address) or pasting it. You can give each one a
   nickname; it stays on your phone. The app refuses your own address and
   duplicates, and needs at least 3. The counter reads "N chosen · any 3 can
   restore".
5. **Split.** Tap **Split my key into N pieces**. This takes a moment and
   happens entirely on the device.
6. **Hand out the shards.** The app shows **one holder's QR at a time**. For
   each holder, in person:
   - The holder opens Settings → **Shards you hold** and scans your screen.
   - Their app checks the shard is addressed to them and shows your address.
     They check it is yours and tap **Keep this piece**.
   - Their app reports "You're now holding a recovery piece."
   - You tap **Scanned**, then **Next holder**.
7. **Finish.** Once at least 3 are marked scanned, **Finish** unlocks. If some
   holders are not present you can tap **Finish — distribute the rest later**
   and come back; the remaining shards stay on your phone until delivered.
8. **Done.** "Your circle has you" shows the shape, for example "5-holder
   circle · 3-of-5 to restore".

> **Tap Scanned only when the holder's phone actually confirmed it.** The app
> takes your word for it. A holder you marked but who never received the
> shard is a hole in your circle you will not discover until you need it.

### Choosing holders

- **People who will still be around.** A circle of five is a bet that at
  least three of them will be reachable, with their phones, when you need
  them. Choose across households and friend groups, not one family.
- **People who keep their phones.** A holder who wipes or loses their phone
  loses your shard with it. Ask holders to tell you if that happens, and
  re-run setup.
- **Not all founders, not all one clique.** The circle is a social graph
  that lives on your phone. It is not secret, but it should not be a single
  point of pressure either.
- **Five is a good number.** Three of five tolerates two absences. Seven is
  the maximum and rarely needed.

### Changing your circle

Settings → Social recovery → **Update my circle** runs the same steps again
with a new list. Your identity and address do not change, and neither does
your key: the new pieces are a fresh split of the same key. Hand a new piece to
everyone in the new circle, not just the new people. A recovery needs three
pieces from the same split. Old and new pieces do not add up together.

**Your old pieces still work.** Enough of your former holders, together, can
still rebuild your key, and nobody can take a piece back. Ask anyone you remove
to forget theirs (Settings → Shards you hold → **Forget**, then **Forget this
piece**). If you no longer trust enough of your old holders, a new circle will
not protect you: start a new identity instead.

## Walkthrough: hold a shard for someone

You may be asked to be in a friend's circle. It costs you nothing until the
day they need you.

1. **Be there when they split.** They will show you one QR code.
2. Open Settings → **Shards you hold** and scan it. The app accepts only a
   real recovery shard. A plain address or any other QR is rejected with an
   explanation, and so is a shard made for a different identity ("This piece
   isn't addressed to you"): your phone could never use it.
3. **Check whose piece it is before you keep it.** The app shows their full
   address and asks. Tap **Keep this piece** only if your friend gave it to you
   themselves and the address is theirs. Anyone can make a code that claims to
   be theirs, and your phone cannot tell. The app then confirms "Piece saved
   for …".
4. **If you already hold a piece for that person** and scan a different one,
   the app says there are two different pieces and asks which to keep. Ask your
   friend, in person or by voice on a number you already had, whether they gave
   you the one you just scanned. If they did, tap **Use the new piece**.
   Otherwise tap **Keep my current piece**. Swap enough real pieces for fakes
   and they cannot recover.
5. **Keep your phone and your wallet.** The shard lives inside your wallet's
   secure storage. If you change phones or reset, it is gone; tell your
   friend so they can re-run setup.
6. **Do not forget a shard** (the "Forget" action on that screen) unless the
   owner asks you to, for example because they took you out of their circle.
   A piece from an earlier split still works with the other pieces from that
   split, so forgetting it when asked matters. The app asks before it drops a
   piece: **Forget this piece** or **Keep it**. Your phone cannot bring a
   forgotten piece back; your friend would have to give it to you again.

You cannot read the shard, and nobody can make you hand it over without your
passphrase. Holding one for someone is safe.

## Walkthrough: help someone recover

When someone whose shard you hold runs a recovery ceremony, they will ask you
to contribute your piece. The ceremony runs on the requester's own device: a
member's new phone or laptop, or the station console for the station's key or
its encrypted volume. Whichever it is, it shows a **request QR** and a
**ceremony fingerprint**.

> **The codes must match.** The ceremony fingerprint is sixteen characters
> (`XXXX-XXXX-XXXX-XXXX`), the same on every screen: the station console,
> `rrn wallet` and the app. A code that does not match means stop.

If the app says your phone cannot use the piece you hold, or that the piece
would not open although your passphrase was right, tell your friend. They can
ask their other holders.

1. Open Settings → Shards you hold → **Help someone recover**.
2. **Scan the request** the station is showing. The app checks that you
   actually hold a piece for the identity the request names; if not, it says
   so and stops.
3. **Confirm.** The app shows the address being recovered and the **ceremony
   fingerprint**. **Read the fingerprint aloud, all four groups, and check
   every character matches the one on the requester's screen.** The request itself carries no proof of who is
   asking; the matching fingerprint, between people who know each other, is
   that proof. A mismatch means someone else is running a ceremony with this
   address: stop.
4. **Enter your passphrase.** Your phone opens your sealed piece and re-seals
   it to this one ceremony.
5. **Show this to your friend.** The app displays a **response QR**. The
   person running the ceremony scans it. The response is useless to anyone
   else and for any other ceremony, so if you truly cannot attend, it is
   acceptable to relay the response over a chat, provided you have confirmed
   the fingerprint with the requester by voice first, on a call to a number
   you already had. A code that arrived in the same chat as the request
   proves nothing.

## Walkthrough: rebuild your key on a new phone

Your phone is gone. You have a new one, the app installed, and at least three
of your holders reachable, with their phones. Reconstruction happens
**entirely on your new device**; the station never sees your key and cannot
help or hinder.

1. **If the old phone was stolen**, or somebody may have found it, first do the
   first two steps of [If your phone or laptop is lost or
   stolen](#if-your-phone-or-laptop-is-lost-or-stolen). You may need a new key
   instead of this walkthrough.
2. On the new phone, at the welcome screen, tap **Recover an existing
   identity**. The app asks **Could somebody else open your old phone or
   laptop?** and gives three answers: **No, nobody can open it**, **Yes,
   somebody may**, and **I’m not sure**. The screen says what counts as yes, and
   **What else counts as yes?** shows more. With either of the last two it says **Don’t bring this identity
   back**. If nobody can, tap **No, nobody can open it**, then **From my
   recovery circle**.
3. **Type your address**, the `rrn1…` string. Read it off your credential
   card, a friend's contact list, or the community list on someone else's
   phone. The app checks it is an address.
4. The app mints a fresh ceremony and shows a **request QR** and, under it, a
   sixteen-character **ceremony fingerprint** in large type. Every holder must
   see this same fingerprint. Never send the code along with the request.
5. **Each holder, in person:** opens Settings → Shards you hold → **Help
   someone recover**, scans your request, and their phone shows the address
   being recovered and the same fingerprint. **They read the fingerprint
   aloud and you confirm it matches yours.** If it does not, stop: someone
   else is running a ceremony with your address. They enter their passphrase
   and their phone shows a **response QR**.
6. **Scan each response.** The app counts pieces gathered. A response made for
   a different request is rejected with an explanation. A wrong or outdated
   piece does not stop the others: scan more holders. Holders from an earlier
   circle of yours can help too, because enough of their pieces also bring you
   back. The app takes at most 16 responses for one request. If it says the
   request is full, start over with a new one and show it only to people in
   your circle.
7. When three good responses are in, your key is rebuilt. Choose a **new
   passphrase**, optionally set up fingerprint or face unlock, and
   **re-pair** with the station as on your first day. Your address, balance,
   standing, and history are exactly as they were.

**If your old phone or laptop turns up later,** see [Erase the old
one](#erase-the-old-one).

If some of the pieces you scanned were not used, the app says so once your key
is rebuilt; tap **Continue**. That is nobody's fault. If you have
had more than one circle, give your current circle fresh pieces.

Leaving the screen part way discards the gathered pieces, and your holders
would have to scan a fresh request; finish in one sitting.

> **Why the fingerprint.** A recovery request carries no proof of who is
> asking. The fingerprint, read aloud between people who know each other, is
> that proof. A holder who skips it can be tricked into helping a stranger
> rebuild your key. The design is in
> [ADR-0016](https://github.com/railroad-network/station/blob/main/docs/adr/0016-station-backup-and-key-recovery.md).

**On a laptop instead:** `rrn wallet recover --station <station> --address <yours>`
runs the same ceremony from a terminal, printing the request QR and the
fingerprint and reading the pasted responses. See
[Using a computer instead of a phone](using-a-computer.md).

**The station's own key** is protected the same way, with members as
holders; the operator's side is
[Backups and key recovery](../operators/backups-and-key-recovery.md).

### Erase the old one

After a recovery, your station knows your key, not the device, so it would
accept the old phone or laptop again. If it turns up, erase the wallet on it.

- **First** ask the people whose recovery pieces you hold there to set up their
  circles again, and help anyone who is recovering now. Those pieces do not
  come with you. From a laptop, also send anything it signed and never sent.
- **On a phone,** open the app's Settings, then **Factory reset**. If you cannot
  unlock the app, uninstall it. If you cannot unlock the phone, erase the whole
  phone. On a laptop, delete the wallet's folder (`~/.railroad/wallet` unless
  you chose another), and any backups and exports stored on that laptop. Keep the
  ones you store elsewhere.
- **Do not ask for the old phone to be unpaired** once your new one is paired.
  The station unpairs by address, and both have yours, so it would cut off the
  new one.

## Walkthrough: export your wallet

The export is your encrypted key, in the same sealed format the wallet keeps
on disk. It is useless without your passphrase, and with your passphrase it
*is* you.

1. Settings → **Export wallet**. Enter your passphrase.
2. The app shows a block of text and a **Copy to clipboard** button. The
   banner says it exactly: "Anyone with this file and your passphrase is
   you."
3. **Move it directly to where it will live**, then clear your clipboard and
   delete any copies along the way. Good homes: a password manager entry, an
   encrypted drive, a file on a laptop with full-disk encryption. A bad home:
   a chat thread, an email to yourself, a cloud drive that syncs to every
   device you own.
4. **Keep the passphrase with it, but not in the same place.** The export
   without the passphrase is a brick. The two together are your identity.

Repeat the export after you change your passphrase; an old export answers
only to the old one.

### Restoring from an export

**On a new phone:** at the welcome screen tap **Recover an existing
identity**. Answer the question about who could open your old phone, as in the
[recovery walkthrough](#walkthrough-rebuild-your-key-on-a-new-phone). Then tap
**From an exported wallet**, paste the exported text, enter
the export's passphrase, then choose a new device passphrase and re-pair. If
your old phone turns up later, [erase it](#erase-the-old-one).

**On a laptop**, into the command-line wallet. Save the exported text in a file,
here `exported.txt`:

```sh
# 1. Restore it, pinned to your community's station. Type the export's
#    passphrase, and type it again to confirm. The copy keeps it.
rrn wallet init --station rrn1<your-station-address> --restore exported.txt

# 2. Re-anchor before signing anything. The restored wallet refuses to
#    sign until it has synced once from the station's network.
rrn wallet sync
```

The command says whose wallet it restored. **Keep an identity on one device at a
time:** stop using it on the other device before you sign on this one. If it says
the file `is neither a wallet file nor the text of a phone export`, copy the
whole exported text again.

The re-anchor step is not optional. A restored wallet may not know what it
signed since its backup, so it refuses to sign until it has synced. Ask the
person before you pay a bill again: a payment your old copy signed can still
arrive, and the bill is then paid twice. The phone app asks the station for your
next payment number each time it pays.

The laptop wallet notices most restores itself, but not a whole-machine
snapshot rolled back with its guard, so run the sync after every restore. If it says the station has no record of your key and the restored copy
has nothing left to deliver, run `rrn wallet sync --start-new-chain`. Details
are in [Use a computer](using-a-computer.md#back-up-the-wallet).

> **Rehearse this once**, on a laptop, while your phone still works. A backup
> you have never restored is a hope, not a plan.

## If your phone will not open your wallet

A phone can stop releasing the wallet it stores, for example after the screen
lock is removed while the fingerprint lock is on. The lock screen then says your
passphrase was not checked and offers **Restore this wallet**.

1. Try to unlock once more first. If you removed only your fingerprint or face,
   add one again in the phone's settings.
2. Tap **Restore this wallet**, then choose your recovery circle or a wallet
   export, as for a new phone.
3. Choose a new passphrase.

Only the stored wallet is replaced. The pieces you hold for other people, your
pairings, and your preferences stay. If the phone can tell that you are
restoring a different identity from the one it was set up for, the app says
**This is a different identity** and waits for you to keep the stored wallet or
replace it. Replacing it removes the other identity's recovery setup and
background sync, and you pair with your station again.

Before it replaces a wallet with another identity, the app asks **Could somebody
else open your old phone or laptop?** with the same three answers. It means the
other device that may still hold the identity you are bringing here. If you
answer **Yes, somebody may** or **I’m not sure**, it tells you not to bring that
identity back and offers **Keep the stored wallet**. The app also asks this when it cannot tell whose wallet it
is replacing, which happens if you had set up neither a recovery circle nor
**Sync while the app is closed**.

## If your phone or laptop is lost or stolen

Do these in order.

1. **Tell the operator at once.** They **unpair** it, so it can no longer sync,
   vouch, or rule or vote on a dispute.
2. **Decide whether anyone else can open your wallet.** Say yes if any of these
   is true:
   - They may know or guess your passphrase.
   - The app or wallet was open when it was taken.
   - **Sync while the app is closed** was on, and they may get past your phone's
     lock or break into it.
   - You are not sure.
3. **If nobody else can open it,** rebuild the same key from your circle, your
   export, or your `rrn wallet backup` folder, and pair again. You keep your
   address, balance, and standing. On a laptop, first make sure everything the
   old one signed has reached the station. A payment still on paper or radio can
   be made again from the new laptop, and then paid twice.
4. **If someone else can open it, do not rebuild and pair the same key.** Once
   it is paired again, their copy is accepted too. Ask the operator to retire
   the key. If anyone later asks the operator to pair or enroll it, the station
   says it was ended and asks first. Start a new wallet and pair it. Have
   someone who knows you vouch for
   you again; it counts once they are established. Set up a new recovery circle
   in the phone app, or make a new `rrn wallet backup` on a laptop. Retiring
   costs nobody you vouched for their place. What the old key held or owed stays
   on it. If you can rebuild the key, [move what it
   held](#commons-left-on-a-retired-key) as soon as it is retired: a thief with
   a copy can take it.
5. **If you took step 4, tell people to stop paying your old address.** The
   station still takes payments to it. Your old key's listings leave the market,
   so write them again under the new key. Tell the other side of each of your
   recurring contracts too: they can [end it at once, with no notice and no
   fee](the-marketplace.md#if-the-other-person-has-been-removed). Nothing ends
   by itself, and your new key cannot end the old one's contracts.
6. **If you held recovery pieces for others,** ask them to set up their circles
   again. You no longer have the piece, and a thief who opens your wallet does.

If you later learn that the stolen wallet was opened, ask the operator to retire
the key then.

Do not create a fresh wallet while you can still safely rebuild this one. A
fresh wallet is a new identity that starts from zero, and the two cannot be
merged.

### Commons left on a retired key

If you rebuild a retired key, from your circle, an export or a backup, you can
pay what it holds to your new key. Your operator does not enroll the old key
again for this. They pair it **for its money only**.

You need a computer with [`rrn`](using-a-computer.md#install). These steps have
been tried with `rrn wallet`, not with the app. Go to your operator in person.
While the old key is paired, anyone else who holds a copy of it can use the
pairing too, so do all the steps in one visit.

1. Rebuild the old wallet in a folder of its own, not the one that holds your
   new wallet. Use one of these:

   ```sh
   # from your recovery circle
   rrn wallet --home <old-folder> recover --station <station-rrn1> --address <old-address>
   # from an export
   rrn wallet --home <old-folder> init --station <station-rrn1> --restore <file>
   # from an `rrn wallet backup` folder
   cp -R <backup-folder> <old-folder>    # <old-folder> must not exist yet
   ```

   Do not add `--force`. It puts this wallet in place of the one in that
   folder.
2. Run `rrn wallet --home <old-folder> pair --url <host:port>` and read the code
   to your operator. The wallet prints the command for them without
   `--money-only`, and a line saying to add it for a retired key. They must add
   it.
3. Run `rrn wallet --home <old-folder> sync`. If it says the station has no
   record of your key's outbox, as it can for a key only ever used on a phone,
   run it again with `--start-new-chain`.
4. Pay your new address, then send it:

   ```sh
   rrn wallet --home <old-folder> pay <new-address> <amount>
   rrn wallet --home <old-folder> submit
   ```

   `submit` says what became of the payment. Its line must say `the station took
   it`, or `the station already had it`. Anything else means that it has not
   gone through.
5. Confirm the payment with your new key. It settles as any payment does.
6. Ask your operator to unpair the old key.

**Pay in parts of less than 5 Commons** if your community is past [bootstrap
grace](vouching-and-standing.md#established-members) and your new key is not yet
established. It cannot confirm a payment of 5 Commons or more.

Through this pairing the old key sees its balance and payments, and pays out
what it holds. It cannot accept a payment or say no to one, vouch, vote, dispute, use the market
or go below zero. A debt stays on it.

A payment for more than what is free is refused whole, as `not-enrolled`. Two
things hold money back. A payment the old key signed holds its amount until it
settles or is cancelled, or runs out if nobody confirms it. The balance `sync`
shows still includes it. A [certificate](when-the-network-is-down.md) holds its
unspent part for 21 days from the day it was issued, by default, though it
expires sooner. Pay less, or wait and pay again. If you have to wait, ask your
operator to unpair the old key meanwhile, then pair it again the same way.

### What a thief with your key can still do

Unpairing does not stop everything. Until the operator retires the key, records
it signs can still arrive by paper, file, or radio. A thief can pay in your name
down to the debt floor, and propose, co-sign, and vote. If their copy and yours
sign different things, nothing freezes the key. A vouch a thief gives in your
name [costs you standing](vouching-and-standing.md#if-you-vouch-for-a-fake-you-lose-standing)
if that key is later ended as a fake, so tell your operator about any vouch you
did not give.

After the key is retired, they cannot publish a listing or agree to one. They
still have what it holds, including anything paid to it later, and any
certificate it already had. They can still vote where a
vote was already open, and confirm payments made to that address. They can also
contest or answer a dispute over its payments. In an emergency already in force,
they can vote on its emergency proposals. If you are a founder, tell the other
founders at once: your seat stays while the founders hold the vote.

## Housekeeping that matters

- **Updates:** install a newer app over the old one. **Never uninstall
  first**; that erases the wallet on the phone.
- **Factory reset** in Settings erases everything the app stores on the phone:
  the wallet, every shard you hold for others, your station pairings, saved
  nicknames and preferences, and the background-sync copy of your key. It does
  not tell the station, so ask your operator to unpair the phone. **Except**
  when you have already moved this identity to another phone: then [do not ask
  for an unpair](#erase-the-old-one). Factory reset is for handing the phone on,
  not for troubleshooting.
- **Change passphrase** is in Settings. Re-export afterwards.

## If you use the command-line wallet

Back up with `rrn wallet backup <folder>`, not by copying the key file. The
outbox and its position live beside the key, and a backup of the key alone
loses the chain. Keep the wallet's guard folder out of your backups (see
[Use a computer](using-a-computer.md#back-up-the-wallet)). Full-disk
encryption on the laptop is your responsibility. After any restore, reach the
station and run `rrn wallet sync` before you sign again, and run it again if
the wallet asks. The wallet does not catch every restore, so the sync is your
step, not the wallet's. Certificates do not carry over a restore. The restored
wallet will not spend against them, and returning one does not free its
headroom. The cap stays reserved until the certificate's expiry plus the
delivery grace and the clock-skew tolerance (see
[Use a computer](using-a-computer.md#back-up-the-wallet)).

The command-line wallet can *rebuild* from a circle (`rrn wallet recover`)
but cannot yet *set one up*; you split your key from the phone app. That
surface is deferred in
[ADR-0028](https://github.com/railroad-network/station/blob/main/docs/adr/0028-non-mobile-member-wallet.md).
A restored wallet may not know about your latest payments, so ask the people you
paid before you pay them again.
