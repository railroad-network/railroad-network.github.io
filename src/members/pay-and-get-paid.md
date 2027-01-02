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

Check before you send: [you cannot take a payment
back](#you-cannot-take-a-payment-back).

**Request** on the Home screen shows your address, so that the other person can
pay you. A member cannot ask for an amount. The one payment request there is
comes from a marketplace listing with a price below zero, which pays you to take
part: when you settle it, you sign a request and the provider confirms it. The
debt-floor check then runs against the provider.

## What you see before you confirm

A payment that waits for your answer is on the Home screen under **Needs you**,
marked **Confirm**, or **Pay?** for a request. See [What waits for
you](index.md#what-waits-for-you).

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
marked **Name saved on this phone**.

A payment request reads as a request. The screen says "This is a request for
you to pay", the confirm button reads **Pay** followed by the amount, and the
other button reads **Decline**. That button sends nothing: [the app cannot say
no yet](#saying-no).

If the app cannot check the proposal, it shows "This couldn’t be checked" and
no button to confirm. The warning asks you to have your operator update the
station, because a station that is too old cannot send the signed copy. You
can still tap **Reject**, which asks first and signs nothing.

## What "Verified" means

Open a payment in the app and look under **Signatures**.

- **Verified**, on the sender's line, means that this phone checked the sender's
  signature on the payment.
- **Confirmed, says your station**, on the receiver's line, is your station's
  word. The phone cannot check the receiver's confirmation.
- **Not checked** means that the phone could not check the payment, or that the
  station lists something different from what was signed. The app then offers no
  way to dispute it from that screen.

## If the station does not answer

Sometimes the phone sends a payment or a confirmation and the reply never
arrives. The app then says it may have gone through, and the button reads
**Check again**. Pressing it presents the same signed record, which the station
accepts at most once.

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

## You cannot take a payment back

Neither the app nor `rrn wallet` can cancel or withdraw a payment you have
signed and sent.

**Before the receiver confirms,** no money has moved. The receiver can [say
no](#saying-no) from a laptop. Otherwise the payment runs out if nobody
confirms it in time: **24 hours** after you signed it. Until then it
counts against your debt floor. Some payments from `rrn wallet` wait longer:
one sent with `--carrier slow` waits 14 days, `--expires-in` sets its own time,
and one backed by a [certificate](when-the-network-is-down.md) can be confirmed
for up to 21 days from the day the certificate was issued, by default. A few
minutes after it runs out, `rrn wallet transactions` shows it as `expired`.

**Reject does not cancel it.** When the receiver taps **Reject**, or
**Decline** on a payment request, the app asks first: **Leave this payment
unconfirmed?** or **Leave this request unpaid?** It says that nothing is sent,
so you are not told, and that the payment ends by itself when it expires. If
they tap **Yes, leave it**, the payment stays pending, and their phone stops
asking them about it until the app restarts. It can still be confirmed until it
runs out. If you paid by mistake, ask them not to confirm it. The app cannot say
no to you yet.

**After the receiver confirms,** you can only [contest
it](contest-a-payment.md), inside the settlement window. After that, only a new
payment the other way puts it right.

## Saying no

When a payment or a request waits for you, you can say no instead of
confirming it, **with the command-line wallet only**. The phone app cannot say
no yet.

```sh
rrn wallet decline <tx-id>    # shows who pays whom, and asks
rrn wallet submit             # nothing changes until your station has it
```

- Nothing is paid. With `rrn wallet`, the other side is told that you said no.
  In the app they see only **Cancelled**.
- It is final. They would have to send it again.
- If they paid against a certificate, that part of their certificate stays used.

A request for money that **you** made can be taken back before it is confirmed,
with `rrn wallet take-back <tx-id>`. A payment cannot be taken back by the
member who made it. [Using a computer](using-a-computer.md#say-no-to-a-payment)
has the steps and the cases to watch.

## The settlement window

| Payment size | Tier | Window |
| --- | --- | --- |
| Small | Tier 1 | 24 hours |
| Larger | Tier 2 | 48 hours |
| 50 Commons and up | Tier 3 | Not available yet: the payment is refused, not shrunk |

These are the shortest windows. Your community can [agree on longer
ones](../organizers/how-decisions-get-made.md#longer-settlement-windows); the
countdown in the app follows what your station uses.

The window is the community's chance to catch a mistake or a lie. During it,
either party can [contest the payment](contest-a-payment.md), which freezes
settlement while a jury is called. If the jury does not decide in time, the
payment stands. If nobody contests, the payment settles.

The window starts when the station receives the confirmation. It starts again
for a payment that was waiting when the station was [restored from a
backup](when-the-network-is-down.md#after-the-station-is-restored). If you paid
with a voucher, the seller can deliver your payment while you are offline, and your
time to contest starts then. See
[Handing over a voucher is paying](when-the-network-is-down.md#handing-over-a-voucher-is-paying).

Larger (Tier 2) payments ask more of the person confirming: they need enough
standing to stake on it. If a dispute cancels a payment, of either tier, the
person who confirmed it loses some standing, unless they raised the dispute.
This is what makes confirming a trade you do not go through with a bad idea.

Payments at or above 50 Commons would need evidence the software cannot yet
weigh, so for now they are refused outright. Split a large trade into smaller
payments over time, or wait for a later phase.

## What "pending" means

A payment is **pending** until it settles: confirmed but still in its window,
or signed and not yet confirmed. **The balance on your Home screen counts only
settled payments.** Under it, Home shows what is **Waiting to go out** and
**Waiting to come in**, and your balance after what is waiting to go out.

What is waiting to go out already counts against your debt floor. The screen
where you send a payment takes it into account too. Neither figure includes
what you have reserved with an offline spending certificate, so the station can
still refuse a payment that looked affordable.

In the app, a payment is not queued while the station is out of reach: the app
tells you and you try again when connected. The command-line wallet keeps
a signed payment pending until it reaches the station, over Wi-Fi later or on
paper. See [When the network is down](when-the-network-is-down.md).

## Good habits

- **Being paid? Confirm before you hand anything over.** The payment is yours
  only once your station has your confirmation: with `rrn wallet`, run `submit`
  first, and see that it says the station took it. The app's “I received this”
  is about the payment.
- **Confirm only a trade you mean to go through with.** Confirming is the moment
  you put your standing behind it.
- **Contest inside the window.** After settlement the payment is final; the
  only remedy is a new payment the other way.
- **Link marketplace payments to the listing.** Paying for an agreed inquiry
  from the marketplace records what the payment was for, which helps if it is
  ever disputed.
