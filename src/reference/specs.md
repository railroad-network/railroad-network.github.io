# Wire specifications

The byte-level formats, for anyone building a client, a scanner app, or a
carrier. They live in the `station` repo and are the authority.

| Spec | What it defines |
| --- | --- |
| [QR payloads](https://github.com/railroad-network/station/blob/main/docs/spec/qr-payloads.md) | The `rrnp:`, `rrncert:`, `rrnspend:`, and `rrnnote:` text formats printed as QR codes for the paper path, including chunking. |
| [DTN bundles](https://github.com/railroad-network/station/blob/main/docs/spec/dtn-bundles.md) | The records carried to the station by a route other than direct Wi-Fi, and the receipt that comes back. |
| [Sealed deliveries and answers](https://github.com/railroad-network/station/blob/main/docs/spec/sealed-delivery.md) | How a delivery is sealed to the station and a receipt to its member. |
| [SMS carrier](https://github.com/railroad-network/station/blob/main/docs/spec/sms-carrier.md) | Records as text-message chunks, the sender registry, rate caps, and what is reserved for the not-yet-built modem gateway. |
| [VMK boot ceremony](https://github.com/railroad-network/station/blob/main/docs/spec/vmk-boot-ceremony.md) | The request and response formats of the encrypted-at-rest unlock ceremony. |
| [Refusal reasons](https://github.com/railroad-network/station/blob/main/docs/spec/rpc-error-reasons.md) | The stable `reason` codes a refusal carries on the console socket and the phone channel, and what each one means to a member. |

Two rules every format follows:

- **Anything signed is canonical CBOR.** The signature covers the
  deterministic encoding of the payload, never the envelope it travels in, so
  the same record is byte-identical on every platform.
- **Carriers are dumb.** Radio, SMS, paper, and the phone transport are never
  trusted with identity, integrity, or secrecy. Signatures and seals do that.

The mobile app verifies its encodings against fixtures in the `station` repo,
so a new signed record kind always lands in both.
