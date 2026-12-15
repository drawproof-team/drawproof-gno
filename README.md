# DrawProof

A verifiable **Commit-Reveal** on-chain raffle realm built for **Gno.land** (`gno.land`).
Anyone can create a draw, register with a cryptographic commitment, reveal secrets, execute the draw, and independently verify the exact winner seed—all directly from the `gnoweb` Render UI without needing a CLI.

## Why DrawProof?

- **No front-running or post-registration manipulation**: Participants commit `SHA-256(address + ":" + secret)` during registration and only reveal `secret` after registration closes.
- **Reveal order can't reorder the list — but the last revealer holds a known bias**: Commitments and revealed secrets are always serialized in **registration order** (`m` commitments, `r` revealed secrets), so the list itself cannot be reordered. But the last person to reveal can compute both outcomes — publish their secret or withhold it — and choose. Withholding disqualifies them from winning, yet it changes the seed and may therefore change the winner, so the bias is real: the last revealer can pick between two seeds. Mitigations: a non-revealer is out of the draw for good, and every input, secret and result stays public and recomputable afterwards, so this is visible after the fact. Accepted for the demo; a production version could add a reveal deposit or use an external randomness source such as drand.
- **Deterministic, independently verifiable math**: The Render page publishes the full `drawproof/v2` preimage breakdown so anyone can recompute `seed`, `uint64_be(SHA-256(seed)[0:8])`, and `winner_index = u64 % r` in Python or any language.
- **On-chain time & state enforcement**: UI countdowns are display-only. Calling `RunDraw` before `revealDeadline` is rejected on-chain (`panic: reveal not ended yet`). Action links appear strictly by state and disappear completely once `Drawn` or `Cancelled`.

## Why not an existing randomness source?

- Gno's official verifiable randomness (`gno.land/r/drand/v0`) is not deployed on the Onyx testnet (404).
- `math/rand` documents itself as predictable and unsuitable for security.
- `p/moul/entropy` labels itself insecure and guessable.

DrawProof therefore derives its seed from every participant's committed secret instead of pretending to have true randomness — and publishes the exact preimage so anyone can recompute it.

## How the 6-Step Demo Works (In Browser UI)

1. **CreateDraw** (`Registration` state): set the title, registration duration (`60–604800`s), reveal duration (`60–604800`s), and winner count (**must be `1` in this version**).
2. **Register** (`Registration` state): Participants submit `SHA-256(g1_address + ":" + secret_bytes)` as hex commitment.
3. **Close / AutoClose** (`Registration` → `Reveal`): once `regDeadline` passes, the next call moves the draw to `Reveal` — block time is what counts, there is no background keeper; `Close` can also be called explicitly.
4. **Reveal** (`Reveal` state): Participants submit their `secret` (in any order). Trying `RunDraw` before `revealDeadline` reverts on-chain.
5. **RunDraw** (`Reveal` → `Drawn` or `Cancelled`): once `revealDeadline` passes, anyone can trigger `RunDraw`. If `r == 0`, the first `RunDraw` extends `revealDeadline` once by the length of the original reveal period (max 24 h); if it is still `0` when the extension ends, the draw becomes `Cancelled` with `extension_count: 1`, and there is **no re-draw** — run a new draw instead.
6. **Verify** (`Drawn` state): The Render page displays the winner, `seed`, `uint64_be`, `index`, and exact `drawproof/v2` preimage byte lengths—and removes all action links.

Registration rules: `secret` is submitted as **lowercase hex** and hashed only after hex-decoding; it must be **16–64 bytes**, otherwise `Reveal` reverts on-chain (not just a UI check). Re-registering from the same address **overwrites** that address's commitment — it does not add a second entry, so the list never contains duplicates.

## Known limitations

- **Sybil**: one person can hold several addresses; the chain cannot prevent it. Accepted for the demo — a production version would rely on identity verification.
- **Host / KOL draws**: the creator gets no privileged path. A host or KOL running a raffle for their audience must commit and reveal under exactly the same rules; after registration closes they cannot add participants, swap the list, or change parameters — the seed would no longer match the commitments and the verification page would immediately show it.

## Cryptographic Specification (`drawproof/v2`)

- **Commitment**: `SHA-256(address + ":" + secret_bytes)`
- **Seed Preimage**:
  `"drawproof/v2" (12B) || u32be(m) (4B) || m * commitment (m*32B) || u32be(r) (4B) || r * (u32be(len) + secret_bytes)`
  (Both commitments and revealed secrets are ordered by **registration index**.)
- **Winner Selection**:
  `seed = SHA-256(preimage)`
  `u64 = uint64_be(SHA-256(seed)[0:8])`
  `winner_index = u64 % r`

## Public Realm Entrypoints

All 7 state-changing entrypoints use `cur realm`:

- `CreateDraw(cur, title, regDurationSec, revealDurationSec, winnerCount)` — `winnerCount` must be **`1`** in this version and `title` must not be empty; each duration is `60 <= sec <= 604800`.
- `Register(cur, drawID, commitmentHex)`
- `Close(cur, drawID)`
- `SetParams(cur, drawID, revealDurationSec)` — `60 <= revealDurationSec <= 604800`; **creator only, and only before anyone registers**.
- `Reveal(cur, drawID, secretHex)`
- `Extend(cur, drawID)`
- `RunDraw(cur, drawID)`

## Local Testing & Development

```bash
# Run full unit & integration test suite (62 tests)
gno test .

# Run local gnodev with empty blocks enabled (flags must precede ".")
# Required so on-chain block time advances with wall-clock time for autoClose
gnodev local -empty-blocks=true .
```

## Testnet Deployment (Onyx)

- **Network**: Gno.land Onyx Testnet (`onyx-1`)
- **Realm Path**: `gno.land/r/g1x3ypr2vhlhygt7vszua2zcgs83mw0j7duasnsm/drawproof`
- **Explorer / UI**: `https://latest.testnets.gno.land/r/g1x3ypr2vhlhygt7vszua2zcgs83mw0j7duasnsm/drawproof`
- **Source Repository**: `https://github.com/drawproof-team/drawproof-gno`
- **Mainnet deployment**: pending (planned after the free GNOT window on 2026-12-16 09:00 Taipei; the mainnet realm link will be added here)
- **Demo Video**: `https://youtu.be/7SmTJEQLN_Y`

### Demo run on this deployment (2026-12-14, Taipei)

- **Source hashes deployed**: `drawproof.gno` sha256 `afde192597068992d081b3af187b3d2e810eb71c1e3f581fbce88bb182042f36`; `gnomod.toml` sha256 `48bf57631ce87a6890c462675e08a84fb16c6cda1b73abb45eb1805f972492cc`.
- **Draw #2 "D5 Demo Draw 2 - 2026-12-14" — Drawn**: registrations in order #0 `g19dnypaner6qg0wekrwz6wpsu07t23cujh5t447`, #1 `g1tr4u4f6nfqrw60x5an6wvc3pe0hkjkqucfzqu3`, #2 `g175p93r0felul5cyxv99tpwhvtz20s9hh02c2vz`; secrets revealed out of order (#1 → #0 → #2); `seed` `20d1e67d4dc0f860d194477a9c8563da1f813a1969b959cc0e0ff3079a348485`; `index = 0`; winner #0 `g19dnypaner6qg0wekrwz6wpsu07t23cujh5t447` (the first revealer was #1, so the winner did not depend on reveal order).
- **Draw #1 "D5 Demo Draw 2026-12-14" — Cancelled**: 0 registrations → first `RunDraw` after `revealDeadline` extended it once (21:29:46 → 21:44:46), second `RunDraw` cancelled it; Render shows `流局（0 人 reveal）`, `延長次數 1`.
- **Participant addresses used**: the demo keys are `demoD`/`demoE`/`demoF` above. The earlier prepared keys `demoA` (`g1e4c920rtaqvvxej7l7r049l7z2sxg3sjnp54xf`), `demoB` (`g1x7wx8hgxhmla9v7z883fp4gjaemr48tvhyeanm`) and `demoC` (`g1ez6866u5l8fx5cxaxam409q37nfv9xcaneu4ng`) could not sign with `gnokey v1.8.1` (`unrecognized KDF type`, keys were created by a different tool version), so three new keys were created for the run; the old addresses hold testnet GNOT only and took no part in the demo.
- **How the demo transactions were sent**: with `gnokey` CLI from the deployer side against `onyx-1` (no browser wallet was connected). Every transaction above is public on chain; the Render UI behaves identically when a wallet such as Adena signs the same calls.


## Repository Structure

- `drawproof.gno` — Core realm logic, commit-reveal state machine, and `Render()` UI
- `gnomod.toml` — Gno module configuration
- `README.md` — Project overview and verification guide
- `LICENSE` — MIT License
