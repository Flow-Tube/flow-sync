# Threat model

No system is attack-proof. FLOW-SYNC/2 aims for defence in depth, and for a complete breach of any store to leak no user data.

## Assets

| Asset | Description |
|---|---|
| User data | Watch history, daily watch time, interests (FlowNeuro and MusicBrain state), likes, playlists, subscriptions and groups, settings, notes, profile names |
| Device keys | Each device's Ed25519 signing key and X25519 key, for one group membership |
| Group keys | The 256-bit key of each epoch and every key derived from it |
| Recovery key | The 256-bit recovery secret, shown once as 24 words and a QR code |
| Availability | Sync keeps working, and a broken or hostile store can't corrupt local data |

## Adversaries

| | Adversary | Capabilities |
|---|---|---|
| A1 | Network attacker | Passive or active on any path between a device and a store, and on the LAN |
| A2 | Store | A malicious or breached server operator, hosting platform, database, S3 or WebDAV provider. Reads and changes everything it stores, at any time, and can withhold, replay, reorder or roll back |
| A3 | Internet attacker | Scanners, exploit kits, denial of service, oversized or malformed input and replay against an exposed server |
| A4 | Lost or stolen device | Has everything the device had, before and after the device is removed |
| A5 | Supply chain | A compromised dependency, base image, CI job or release step |

## Goals

| Goal | Against | Mechanism | Limit |
|---|---|---|---|
| **G1** Confidentiality of all user data | A1 A2 A3 | Every object is encrypted with AES-256-GCM under a key derived per object from the epoch key ([crypto.md](crypto.md)). Epoch keys reach members only as HPKE wraps to their X25519 keys. The server only verifies signatures and never holds a key that opens data. | Object counts, padded sizes, timing, number of members, and device public keys are visible to the store. |
| **G2** Integrity and authenticity | A1 A2 | Every object is signed by its sender's Ed25519 key, and its header (group, epoch, type, sender, sequence, previous hash) is the AEAD's associated data. Roster entries are signed, hash-chained, and checked by every device from genesis. | A linked device that is compromised can sign anything (non-goal N2). Once removed, its log ends at the `cut` in its removal, for every device that has read that removal: what it writes later isn't read. A device that hasn't read the removal yet still reads what it writes, and what it wrote before the `cut`, or that a device had already read, stays. A device restoring from the recovery key can't tell whether the roster it is shown is the newest. It reads what the devices on that roster wrote, and it doesn't see what came later. |
| **G3** The store can't add a device | A2 | An `add` entry needs a member's signature and the new device's own signature. A new device pins the roster head it receives over the pairing channel, which both users confirmed with the 6-digit code. The group id commits to the genesis keys, so a store can't write a genesis of its own for the group. | In the [admin-token join](protocol.md#joining-with-the-admin-token) the server carries the code, so it gets one guess at the six digits per attempt (1 in 10<sup>6</sup>). A wrong guess shows the user different digits. |
| **G4** A removed device, or one that left, reads nothing synced after it is gone | A4 | Removal starts a new epoch whose key is wrapped only to the remaining members. A device that leaves can't start that epoch itself, so the first remaining device to write after its `leave` starts it with `rotate`. The server refuses the device's tokens from the moment its removal or `leave` is appended. Device keys belong to one membership and are deleted on leaving. | The device keeps everything it had already received. Objects that devices sealed under the old epoch before they saw the removal or `leave`, for example while offline, or under an entry that started the same epoch and lost a fork, stay under that key on every store. On WebDAV and S3 they stay readable to a device that kept its keys and the store's credentials; on a Flow server, which refuses its tokens, only with the operator's help. Until it is removed, a stolen device is a linked, compromised device. On WebDAV and S3, a removal binds a device only once it has read the entry, and only as well as the store's credentials are protected: a device that kept them can hide that entry from a device that hasn't read it, or offer that device a rival. Once a device holds both, it stops and asks the user. A device restoring from the recovery key holds no state, so a store can show it an older roster that still lists a removed device. A restore signs out every device the user doesn't choose before it seals any data, so that device gets only keys that seal the new device's name. A device the user chooses keeps reading, whatever name it shows. Words made after a removal exist only on rosters that hold it, so they can't be used on an older one. So on these stores a removal is complete only once [the login is replaced](protocol.md#replacing-a-stores-login). Until then the device can still delete objects, and readers stop at that gap in a sender's log. A login sealed by a device that has seen only a rival is exposed to that rival. On the LAN, members still serve a removed device the roster, so it learns of its removal: it sees the devices added after it and their sealed names, and gets no keys, objects or live messages. |
| **G5** Reordering, replay and rollback are detected | A2 | Each device's objects carry a sequence number and the hash of its previous object. Snapshots carry a version vector. Devices keep every roster entry they have applied, stop writing if a store no longer shows one, and remember the highest sequence seen per device. Every change batch names its sender's roster head, so devices can compare views. | A store that freezes the view of a device which never compares state with another device (through acks, the LAN or a second store) can't be detected. Withholding is detected only once devices compare state, and it has no time limit: a store can keep a removal from a device that is online and syncing, for as long as it chooses, and that device goes on sealing under the old key. The apps stop and warn when a roster goes backwards or forks. They don't yet compare the heads in change batches, or warn about a replayed object with different bytes, an object under a later epoch, or a long silence from every other device. |
| **G6** Minimal metadata | A2 | Device ids are hashes of public keys. Object names contain only ids, epochs and sequence numbers. Profile ids and names exist only inside ciphertext. Plaintext is padded with PADMÉ. The server stores no IP addresses and logs no content, keys or tokens. | That a sync happened, and its rough size, stay visible (non-goal N1). |
| **G7** A server compromise doesn't reach the host or other data | A3 A5 | Distroless non-root image, read-only root filesystem, all capabilities dropped, `no-new-privileges`, one data volume. One group per instance, so there are no other tenants. Signed images with build provenance and an SBOM, reproducible builds, pinned dependencies. | A host that already controls the server is out of scope (non-goal N3). |
| **G8** Availability | A3 | Size limits on every input, strict schemas, rate limits per device and per IP (IPs kept in memory only), temporary bans, storage quotas, timeouts. Apps apply each batch in one local transaction and never apply an object that fails verification. | A host's own limits (credits, daily request caps) can pause sync. A store can always refuse service. A device that holds a member's key and write access to a store without linear appends can pause a group until the user chooses a side. Pausing deletes nothing. |

## Non-goals

- **N1** Hiding from the store that a sync happened, or its rough size. Padding reduces what sizes reveal. An object's type is in the clear, so a store also sees that a login was replaced.
- **N2** Protecting against a device that is still linked and compromised. Removing it restores G1 for later data, provided whatever it installed goes with it: a recovery key it set is replaced by the removal, and devices it added are removed only if the user picks them. A device that set the key and then left stops the others writing until the words are replaced.
- **N3** Protecting a server from a host that already controls it. G1 still holds, because the server never sees keys.

## Assumptions

- Each platform's CSPRNG, keystore and the libraries named in [crypto.md](crypto.md) work as documented.
- Users compare the 6-digit code during pairing. If they don't, an attacker who also has the QR code's contents could pair in their place.
- The QR code is shown only to the person pairing, except in the admin-token join, which gives the code to the server by design. Its token and ephemeral key are single-use and expire with the pairing slot. Anyone who has the token can use up the code, which costs the user a new one.
- Users keep the recovery key private. Anyone with it can restore the group once and sign out its other devices (see [protocol.md](protocol.md)).

## Consequences of losing secrets

| Lost or stolen | Effect | Response |
|---|---|---|
| One device | The thief reads what that device had. While it is linked, it can also set the recovery key and add devices | Remove it from another device: new epoch, server revokes it, a recovery key it set is replaced. Remove any devices you don't recognise |
| Every device, recovery key kept | Nothing lost | Restore onto a new device with the recovery key |
| Recovery key, devices kept | An attacker with the words can restore once, and sign out every other device | Make a new recovery key on any device first; the old one stops receiving epoch keys. If they restored first, and the devices were signed out, start a new group: each device keeps its own copy of the data |
| Every device and the recovery key | The data can't be recovered by anyone, including the server operator | None. This follows from G1 and is stated plainly during setup |
