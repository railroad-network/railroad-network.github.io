# Radio and text message

Between "phones on the station's Wi-Fi" and "a printed sheet in a pocket" sit
two electronic carriers. **LoRa radio** moves signed records kilometres with
no infrastructure at all. **Text message** could move them anywhere a phone
has signal. One is built and bench-proven; the other stops at a software seam.
This page says which is which and how to bring the radio up.

Both are **dumb carriers**. They see only signed records. They are never the
identity, the integrity, or the encryption boundary: a record that crosses a
radio is checked at the station exactly as if a courier had walked it in. That
is locked in
[ADR-0013](https://github.com/railroad-network/station/blob/main/docs/adr/0013-federation-transport-reticulum.md).

## What each one leaks

A **delivery**, the records on their way to the station, is sealed so that only
that station opens it. The **receipt** going back is sealed to its member. Over
radio and by text message, as on paper, nobody in between can read who paid
whom, how much or the memo. That includes a radio listener, a relay node, the
operator of a station that only passes a file on, and the phone network.

A voucher or a payment note is not sealed. A member who texts one by hand shows
it to the phone network.

A later theft of a key opens what was saved. Whoever records deliveries and
later gets the station's key can read them, and receipts fall the same way to a
member's key
([ADR-0047](https://github.com/railroad-network/station/blob/main/docs/adr/0047-a-delivery-and-its-answer-open-only-to-their-reader.md)).
Reticulum also encrypts the link between the two stations' adapters, which this
project has not audited and does not count as a protection boundary
([threat
model](https://github.com/railroad-network/station/blob/main/docs/threat-model.md)).

A carrier also adds **metadata**, which no seal hides. A radio listener learns
when a station sends and how much, can find the transmitter, and sees from its
unencrypted announcements, named `rrn-station`, what it is. A phone number has
an owner and a carrier that logs who texted whom, and when. A community under
surveillance pressure should route sensitive traffic on
[paper](courier-desk.md), which has no electronic trace, and treat radio and
SMS as conveniences for reach.

## LoRa radio

The station does not speak radio itself. It supervises **Reticulum**, a mesh
networking stack that drives LoRa boards running the RNode firmware, and
carries sealed deliveries over it. Adding a radio is a firmware and configuration
change, not a code change.

### Status

| Piece | State |
| --- | --- |
| Reticulum sidecar, supervised by the station | Built. Off by default. |
| Delivery push and receipt over the radio | Built. Two radios verified over the air on the bench on 2026-09-11, before deliveries were sealed. |
| Pacing to the radio settings | Built. |
| Field acceptance at real range | **Pending**: a human sign-off with the checklist in the bring-up guide. |

The full procedure, with board compatibility, flashing, the frequency and power
table by region, and the acceptance checklist, is the
[LoRa radio bring-up guide](https://github.com/railroad-network/station/blob/main/docs/lora-radio-bringup.md)
in the `station` repo. This page is the map; that guide is the territory.

### Hardware

You need **two** radios to test a link: one at the station, one at a peer. A
board must carry a Semtech LoRa transceiver, be on the RNode firmware's
supported list (LilyGO T-Beam and T3, Heltec LoRa32, RAK4631-class boards are
common choices), and match your regional band on both ends.

On Linux, first give the account that runs the station the serial port, from
your own shell:

```sh
sudo usermod -aG dialout railroad
sudo systemctl restart rrn-station
```

To flash a board, run these in a `station` checkout, as the user that runs the
station. On Linux that is the station shell, `sudo -iu railroad`, with its own
clone of the repository in `/var/lib/railroad/station`:

```sh
scripts/reticulum/install.sh
export PATH="$HOME/.local/share/rrn-reticulum/bin:$PATH"   # in each shell that uses the tools
rnodeconf --autoinstall
```

`rnodeconf` cannot identify a board that does not run RNode firmware yet. It
asks you to pick the board from a list, so find yours on the firmware's
supported list before you flash it.

### The sidecar

The station runs the Reticulum daemon as a managed child: version-pinned,
restarted with backoff, killed cleanly on shutdown. Its loss is a connectivity
event, never a reason the station exits. Two things before you enable it:

- **Install it yourself.** Reticulum is not bundled.
  `scripts/reticulum/install.sh` installs only the files whose hashes the
  `station` repo records, into `~/.local/share/rrn-reticulum`, and prints the
  paths for `config.toml`. It needs Python 3.11 to 3.15 on 64-bit Linux
  (Raspberry Pi OS 64-bit included) or on a Mac with Apple silicon. On
  Debian-based systems you may first need `sudo apt install python3-venv`. The station
  refuses to manage a version other than the one it was validated against, any
  `1.5.x`.
- **Know what you are installing.** Reticulum is under its own licence,
  permissive but with two use restrictions, and not an OSI-approved one. The
  station never links it; by enabling the sidecar you choose to run that
  separate program. If that is a problem for your community, leave it off.
  Nothing else depends on it.

Then, in the station's `config.toml`, change these lines. `station init` already
wrote the `[sidecar]` and `[lora]` sections, so do not add a second one: a
section written twice stops the station from starting. Only `[lora.rnode]` and
`adapter_script` are new.

```toml
[sidecar]
enabled = true                 # off by default
rnsd_path = "/var/lib/railroad/.local/share/rrn-reticulum/venv/bin/rnsd"

[lora]
# An absolute path: the station resolves it against its working directory,
# which is "/" under systemd.
adapter_script = "/var/lib/railroad/station/scripts/reticulum/lxmf_adapter.py"
adapter_python = "/var/lib/railroad/.local/share/rrn-reticulum/venv/bin/python"

[lora.rnode]
port = "/dev/ttyACM0"          # the radio's serial port
frequency_hz = 867200000       # NO default: must be legal for your region
tx_power_dbm = 7               # NO default: start low, respect your region's cap
# bandwidth_hz = 125000        # optional, defaults shown; must match on every node
# spreading_factor = 8
# coding_rate = 5
```

On first run the station writes a Reticulum configuration under the data
directory with the matching radio interface, and never overwrites your edits
afterwards. If `[lora.rnode]` is absent, the generated configuration carries a
commented example and a pointer to the guide instead. **The station never
transmits on a frequency or power that nobody chose.**

> **Warning.** Choosing a frequency and power that are legal where
> you operate is your responsibility, and it varies by country. Antenna gain
> counts toward the radiated-power cap. The bring-up guide has a starting
> table by region and links to the regulators; confirm before keying up, and
> when in doubt transmit at the lowest power that carries the link.

> **Tip.** If the station already ran once before you added `[lora.rnode]`,
> the generated Reticulum config is on disk without a radio and is not
> regenerated. Delete it (the station rewrites it on the next start) or add
> the interface stanza by hand.

> **Tip.** A station set up with an earlier version may still limit the radio.
> Remove any `airtime_limit_long`, `airtime_limit_short` and `announce_cap`
> lines from that file, and `raw_bytes_per_sec` and `duty_cycle_percent` from
> `config.toml`, unless you mean to keep a limit.

### What a delivery counts against

Records that arrive by radio count against the [daily
limit](run-a-station.md#when-a-members-writes-run-out) of the member whose
delivery it is. The courier pays nothing. Someone who has reached it gets `write-limit` back at
once for what has to wait, and the station keeps no copy of that answer, so they
send the record again later.

### How fast the station sends

The radio holds about 6 kB that it has not sent yet and drops what does not
fit, without telling anyone. The station therefore paces what it hands to
Reticulum. A sealed delivery shows no record kinds, so every push is queued as
money, and a payment can wait behind a delivery of votes. The station works
the pace out from `spreading_factor`, `bandwidth_hz` and `coding_rate`: about
74 frame bytes a second at SF8 and 125 kHz, or some 27 seconds for a 2 kB
message. These are formula values until the field test measures them. Your own
`[lora] raw_bytes_per_sec` replaces the worked-out pace.

By default nothing limits how long the radio is on air. If you have to follow a
local transmit rule, set `[lora] duty_cycle_percent` (`1.0` where the limit is
1 %, as on the common EU 868 MHz sub-bands). The station then slows its pace,
and writes the radio's own limits into a Reticulum configuration it generates.
It never rewrites an existing one, so after you set or change the figure,
delete `<data_dir>/reticulum/config` or edit those lines yourself, then restart
the station. Every key is in the [configuration
reference](../reference/configuration.md).

### Watching traffic cross

```sh
rrn status          # the connectivity block: the sidecar and the radio adapter
rrn dtn status      # every tracked push: sheet id, state, attempts and peer
```

A push is `pending`, then `answered, not checked` once an answer comes back, or
`abandoned` after a week of retries. The sending station cannot check the
answer, because it is sealed to the member, so treat the state as a hint and
the member's receipt as the proof. Nothing is dropped silently. To send by
hand:

```sh
rrn dtn bind --destination <this station's Reticulum hex>   # publish your own reachability
rrn dtn push --peer <peer hex> --bundle delivery-<id>.sealed  # returns "queued"; watch status
rrn dtn answers --out answers/                              # the answers, as sheets for their members
```

A member on the command-line wallet produces `delivery-<id>.sealed` with
`rrn wallet export bundle`, having signed with `--carrier slow` so the record
survives a slow link. It is sealed to the station their wallet names, which
should be the community's writer, so the operator who sends it cannot read it.
The member gets their receipt from `rrn dtn answers` at the sending station,
by a sync when they next reach the writer's network, or as a receipt sheet from
the [courier desk](courier-desk.md), and applies a sheet with
`rrn wallet receipts apply`.

### The scripted acceptance run

`scripts/field-test-lora.sh` in the `station` repo drives one sealed delivery
across the radio and confirms an answer returns, printing pass or fail per
stage. Start a station on each of two machines yourself, then run the
receiver role first (it prints the destination hex the sender needs) and the
sender role second. `--dry-run` rehearses every stage with no hardware and is
what continuous integration runs.

Two `rnsd` instances cannot share one host, so this is two machines, not one.

## Text message

SMS is designed as a **carrier for already-signed records**, never as a way
to command the station. A phone with cellular text but no data encodes its
outbox into text chunks, texts them to the station's number, and the station
texts the signed receipt back, both sealed. The feature-phone model, a person texting
`PAY 5 TO ALICE` with the station holding their keys, is out of scope by
decision: keys stay with members
([ADR-0006](https://github.com/railroad-network/station/blob/main/docs/adr/0006-m1-client-architecture.md)).

### Status

| Piece | State |
| --- | --- |
| Wire codec: records as text chunks that survive a carrier's mangling | Built and tested. |
| Sender registry: a member binds their own number with a signed record | Built. |
| Per-sender rate cap, money-first outbound pacing | Built. |
| Station relay, tested against a mock gateway | Built. |
| **The physical modem gateway** | **Not built.** |
| The app composing texts | Not built. |

Because there is no gateway, **SMS cannot be switched on today**. The `[sms]`
section of the configuration exists and is off by default; an enabled section
without a modem backend is supervised but idle. When the gateway lands it
will be a local USB GSM modem, not a cloud texting service, so that it works
with no account and no internet, the same posture as the radio.

What is built is enough to know how it will behave:

- **The sender registry is spam control, not security.** A sender number is
  forgeable; the signatures inside the texts are the boundary. The default
  policy processes texts only from numbers a member has bound to their
  identity. The rate cap is sixty inbound texts per sender per hour.
- **There is no acknowledgement protocol in SMS.** Reliability is re-send
  driven, exactly like paper: a member keeps texting their outbox until the
  receipt comes back, and the station re-ingests idempotently.
- **The carrier sees who texts whom**: both numbers, the timing, the size and
  the bytes. The bytes are sealed, so it cannot read a delivery or a receipt.

The format is pinned in the
[SMS carrier spec](https://github.com/railroad-network/station/blob/main/docs/spec/sms-carrier.md).

## Where each carrier fits

| Situation | Reach for |
| --- | --- |
| Members on the community Wi-Fi | Nothing extra: phones and wallets sync directly. |
| A member across the valley, no internet either end | Radio, if both ends have one. Otherwise paper. |
| Sensitive traffic, surveillance pressure | Paper. No electronic trace. |
| Cellular signal but no data | Paper today. SMS once the gateway exists. |
| Volume too large for a sheet | The radio, or a [smaller first batch](courier-desk.md#limits-worth-knowing). |

All of them end at the same front door. Whatever the carrier, the station
checks every signature, every nonce, and every window as if the member had
been standing in front of it.
