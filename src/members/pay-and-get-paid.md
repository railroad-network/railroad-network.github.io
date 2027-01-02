# Pay and get paid

A payment in Railroad Network is a conversation between two people, witnessed
by the station, with a pause built in before it becomes final.

## The three steps

1. **Propose.** You sign a payment to someone's address for an amount. The
   software checks it would not take you below the [debt floor](what-is-a-common.md#the-debt-floor)
   and sends it to the station.
2. **Confirm.** The receiver sees the proposal and confirms it. Nothing moves
   yet. Confirming starts the **settlement window**.
3. **Settle.** When the window closes with no dispute, the station records the
   settlement and both balances move. The payment is now final.

A proposal that is never confirmed simply expires. You cannot cancel a payment.
Once it is confirmed, you can only
[contest it](contest-a-payment.md).

You can also **request** a payment: you sign a request, the payer confirms it.
The debt-floor check then runs against the payer at confirmation time.

## What you see before you confirm

The app does not take the station's word for what you are confirming. It
fetches the proposal's signed copy from the station, checks the signature on
your phone, and shows the amount, who it is from, and what it is for from that
copy. Confirming signs that proposal and nothing else.

Home and History say who each payment is with in the app's own words. If you
saved a nickname for someone, the row shows it with their short address beside
it, so a nickname never stands in for an address. A note someone wrote appears
in quotation marks on its own line. A notification about a payment carries only
the amount and the short address.

Before you sign a payment, check who it goes to. The app shows the whole
address above the button, in groups of four. Compare it, group by group, with
the other person's address screen: they tap **Request** on their Home screen,
or **Settings → Your address**. You see the whole address when you send, when
you pay a payment request, and when you pay or set up a contract from a
marketplace inquiry. If you saved a name for them, it appears with the address,
marked **Name saved on this phone**. An app that shows only a short address
there is older, so ask for a newer build.

A payment request reads as a request. The screen says "This is a request for
you to pay", the confirm button reads **Pay** followed by the amount, and the
other button reads **Decline**.

If the app cannot check the proposal, it shows "This couldn’t be checked" and
no button to confirm. The warning asks you to have your operator update the
station, because a station that is too old cannot send the signed copy. You
can still reject the proposal, which signs nothing.

## If the station does not answer

Sometimes the phone sends a payment or a confirmation and the reply never
arrives. The app then says it may have gone through, and the button reads
**Check again**. Pressing it presents the same signed record, which the station
accepts at most once. An older app has no **Check again** for this. If yours
does not show it, look in History before you press again.

The app also sends the same record when you press again after an unanswered
vouch, listing, inquiry, or message with the same content. Those buttons keep
their names, and the app asks you to check before you try again.

The app remembers an unanswered try only while it stays open. If Android has
closed the app since, check before you try again, in History for a payment.

If you change the amount, the receiver, or the note while an earlier payment is
unanswered, the app first asks the station about the earlier one. If that one
arrived, the app says so and does not send the new one until you send it again.

The app explains a refusal in its own words. Where there is a **Details** link,
it shows the code to pass on to your operator. A station can also refuse a new
payment because you have sent a lot lately, whatever the payment is. See [A
daily limit on what you send](index.md#a-daily-limit-on-what-you-send).

## The settlement window

| Payment size | Tier | Window |
| --- | --- | --- |
| Small | Tier 1 | 24 hours |
| Larger | Tier 2 | 48 hours |
| 50 Commons and up | Tier 3 | Not available yet: the payment is refused, not shrunk |

The window is the community's chance to catch a mistake or a lie. During it,
either party can [contest the payment](contest-a-payment.md), which freezes
settlement while a jury is called. Do not count on it yet: the phone app does
not show a called juror the case. Jurors with the [command-line
wallet](using-a-computer.md#disputes-from-a-laptop) can rule. Where jurors use
the phone app, expect the payment to stand. If nobody contests, the payment
settles.

The window starts when the station receives the confirmation. If you paid with a
voucher, the seller can deliver your payment while you are offline, and your
time to contest starts then. See
[Handing over a voucher is paying](when-the-network-is-down.md#handing-over-a-voucher-is-paying).

Larger (Tier 2) payments ask more of the person confirming: they need enough
standing to stake on it. If a dispute cancels a payment, of either tier, the
person who confirmed it loses some standing, unless they raised the dispute.
This is what makes confirming a real-world trade you did not actually receive a
bad idea.

Payments at or above 50 Commons would need evidence the software cannot yet
weigh, so for now they are refused outright. Split a large trade into smaller
payments over time, or wait for a later phase.

## What "pending" means

Your balance screen shows two numbers: what has **settled**, and what is
**pending** (confirmed but still in its window, or signed but not yet
delivered to the station). Pending amounts already count against your debt
floor, so you cannot spend the same headroom twice.

In the app, a payment is not queued while the station is out of reach: the app
tells you and you try again when connected. The command-line wallet keeps
a signed payment pending until it reaches the station, over Wi-Fi later or on
paper. See [When the network is down](when-the-network-is-down.md).

## Good habits

- **Confirm only what you actually received.** Confirming is the moment you
  put your standing behind the claim that the trade happened.
- **Contest inside the window.** After settlement the payment is final; the
  only remedy is a new payment the other way.
- **Link marketplace payments to the listing.** Paying for an agreed inquiry
  from the marketplace records what the payment was for, which helps if it is
  ever disputed.
