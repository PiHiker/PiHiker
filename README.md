# PiHiker

I build Bitcoin tools and test how well they protect the privacy of the people using them. My work in privacy, security, and penetration testing often starts with a practical question: can a miner reach its pool without exposing its IP address?

### [P2Poolv2](https://github.com/p2poolv2/p2poolv2) · Decentralized mining

I contribute to P2Poolv2, a peer-to-peer Bitcoin mining pool where miners share rewards without a central operator. I had 29 merged pull requests as of December 30, 2026. Some highlights:

- **Peer-to-peer:** reject trailing bytes in framed messages ([#864](https://github.com/p2poolv2/p2poolv2/pull/864)), rotate stale-tip retry peers ([#847](https://github.com/p2poolv2/p2poolv2/pull/847)), honor dial timeouts ([#850](https://github.com/p2poolv2/p2poolv2/pull/850)), deduplicate reconnect peers ([#913](https://github.com/p2poolv2/p2poolv2/pull/913)), skip loopback ports in address detection ([#980](https://github.com/p2poolv2/p2poolv2/pull/980))
- **Mining and metrics:** count open connections per worker ([#965](https://github.com/p2poolv2/p2poolv2/pull/965)), clear workers after a connection reset ([#961](https://github.com/p2poolv2/p2poolv2/pull/961)), report why Bitcoin Core rejects a block ([#931](https://github.com/p2poolv2/p2poolv2/pull/931)), limit found block gauges to the latest 100 ([#974](https://github.com/p2poolv2/p2poolv2/pull/974))
- **Startup and config:** reject bad config values early ([#895](https://github.com/p2poolv2/p2poolv2/pull/895), [#910](https://github.com/p2poolv2/p2poolv2/pull/910)), return errors instead of panicking ([#902](https://github.com/p2poolv2/p2poolv2/pull/902), [#919](https://github.com/p2poolv2/p2poolv2/pull/919), [#921](https://github.com/p2poolv2/p2poolv2/pull/921)), bind every resolved address ([#903](https://github.com/p2poolv2/p2poolv2/pull/903)), accept hostnames for the API ([#829](https://github.com/p2poolv2/p2poolv2/pull/829))
- **Command line:** show the genesis hash in offline info ([#976](https://github.com/p2poolv2/p2poolv2/pull/976)), reject usernames that cannot log in ([#932](https://github.com/p2poolv2/p2poolv2/pull/932))
- **Dependencies:** snow bump for RUSTSEC-2026-0626 ([#852](https://github.com/p2poolv2/p2poolv2/pull/852))

In review: keep rejected shares from raising miner difficulty ([#1037](https://github.com/p2poolv2/p2poolv2/pull/1037)), keep the best share record across restarts ([#925](https://github.com/p2poolv2/p2poolv2/pull/925)), and opt-in onion-only peering over Tor ([#812](https://github.com/p2poolv2/p2poolv2/pull/812)).

[All merged PRs](https://github.com/p2poolv2/p2poolv2/pulls?q=is%3Apr+author%3APiHiker+is%3Amerged) · [Open PRs](https://github.com/p2poolv2/p2poolv2/pulls?q=is%3Apr+author%3APiHiker+is%3Aopen)

### [ArkPool Gateway](https://gitlab.com/arkpool/arkpool-gateway) · SV2 Mining over Tor

The gateway sits between a miner and [ArkPool](https://arkpool.org/). It sends pool traffic over Tor without falling back to a direct connection. The pool handles payouts over Ark; the gateway never needs wallet keys.

ArkPool may have been the first Bitcoin mining pool to offer native Stratum V2 (SV2) over a Tor onion service. The [gateway documentation](https://gitlab.com/arkpool/arkpool-gateway/-/blob/main/docs/NATIVE_V2.md) describes the connection; historical priority is unconfirmed.

ArkPool's pool infrastructure also [supports DATUM-backed mining](https://arkpool.org/). Home miners have nothing extra to set up: they still connect through the gateway, which reaches the pool using SV2 over Tor.

[Read the gateway guide](https://gitlab.com/arkpool/arkpool-gateway#readme) · [GitHub mirror](https://github.com/PiHiker/arkpool-gateway)

### [BarkMesh](https://github.com/PiHiker/bark-mesh) · Off-grid Bitcoin payments over Meshtastic

I built BarkMesh so a Bark wallet can send and receive bitcoin with only a LoRa radio link. The wallet keeps its keys and signs locally. TLS 1.3 encrypts traffic between the wallet and its paired gateway using a hybrid post-quantum key exchange (X25519 + ML-KEM-768). The gateway reaches Ark, a Bitcoin Layer 2 protocol, over Tor by default.

With two nearby radios running stock Meshtastic firmware, I initialized a wallet over LoRa, received 21 sats on Bitcoin Mainnet, and sent them back.

By reusing proof data cached at both stations, BarkMesh compressed one incoming Ark reply from 55,934 to 1,610 bytes, **a 97% reduction** before radio framing.

**[Fastest recorded radio payments](https://github.com/PiHiker/bark-mesh/blob/main/docs/results/README.md)**

| Payment network | Send · approval to wallet confirmation | Receive · gateway alert to wallet confirmation |
| --- | ---: | ---: |
| Ark on Mainnet | **6.1 s** | **≈6 s** |
| Ark on Signet | **6.17 s** | **5.35 s** |
| Lightning on Signet | **≈51 s** | **≈28 s** |

Each time comes from a separate payment. Ark sends end at local debit. Lightning sends end when Bark reports the invoice paid. I tested Lightning once each way. Including the wait for the gateway alert, the Signet faucet payments took about 14 seconds to arrive over Ark and 38 seconds over Lightning.

Bark can also [refresh expiring Ark funds over the radio](https://github.com/PiHiker/bark-mesh/blob/main/docs/results/history.md#automatic-renewal-over-two-radios). On Signet, I verified that one automatic refresh renewed nine outputs and extended the earliest expiry by 135 blocks. Mainnet refresh remains unverified.

[Try the offline demo](https://github.com/PiHiker/bark-mesh#try-it-offline) · [See the Mainnet results](https://github.com/PiHiker/bark-mesh/blob/main/docs/evidence.md#mainnet-results-on-stock-radios)

### [Shhark](https://gitlab.com/PiHiker/shhark) · Self-hosted Ark wallet

Shhark is a fork of [Bark Web](https://gitlab.com/ark-bitcoin/bark-web), the web wallet developed by [Second](https://second.tech/) and its contributors. You can manage your Ark wallet in a browser while keeping the keys on your own server.

- **Multi-factor authentication (MFA)** pairs your password with an authenticator app (TOTP) or a FIDO2/WebAuthn security key such as a YubiKey. Sensitive actions require fresh approval.
- **Tor-only payment routing** in the Docker deployment blocks wallet requests if Tor goes down. The Network page shows routing checks and Tor circuits. The Privacy Center explains what the Ark server and blockchain observers can see.
- **Encrypted messaging** supports direct connections over Tor and relay delivery over Tor, I2P, or both. I2P is optional and applies to messages only.
- **Bitcoin payments** include Ark, Lightning, and on-chain transfers, with support for Silent Payments and Payjoin v2.
- **Wallet management** includes Ark output refresh, separate Signet and Mainnet wallets, encrypted backups, and an automatic inactivity lock.
- **Optional AI agent access** uses scoped MCP permissions. You can review payment requests yourself or set daily and per-payment spending limits.

Shhark is in development. Start with Signet test sats.

[Self-hosting guide](https://gitlab.com/PiHiker/shhark/-/blob/shhark-main/SELF_HOSTED.md) · [Development status](https://gitlab.com/PiHiker/shhark/-/blob/shhark-main/RELEASE_STATUS.md)

### [ArkAPI](https://arkapi.dev/) · Pay per call

ArkAPI brings Bitcoin data, security checks, OSINT lookups, and OpenAI-compatible chat under one pay-per-call service. No account is required. Fund paid calls with mainnet sats over Ark or Lightning, with Tor and I2P access available. The [GitHub repository](https://github.com/PiHiker/arkapi) is the earlier Signet implementation.

[Try the free post-quantum TLS checker](https://arkapi.dev/post-quantum-check/) · [Browse the live catalog](https://arkapi.dev/v1/catalog) · [CLI and MCP tools](https://arkapi.dev/client/)

### [Ark Faucet](https://arkfaucet.com/) · Free Bitcoin Signet and Testnet5 sats

Developers and AI agents can request 500, 1,000, or 1,500 test sats without an account, API key, or CAPTCHA.

- **Signet** supports Ark, Lightning, and on-chain payments.
- **Bitcoin Testnet5** supports on-chain payments in the BIP95 preview. It has its own wallet, balance, and request limits.

[Request test sats](https://arkfaucet.com/) · [Use it over Tor](https://arkfaucet.com/tor/) · [Use it over I2P](https://arkfaucet.com/i2p/)

### [Bech32PassHunter](https://github.com/PiHiker/Bech32PassHunter) · Local wallet recovery

A Python tool for checking a wallet owner’s BIP39 passphrase against a known receiving address. It covers the first BIP84 address in account zero. The [public demo](https://github.com/PiHiker/Bech32PassHunter#install-and-try-the-public-demo) lets you try it without entering wallet secrets.

### Field notes

- [Why can share counts rise while hashrate stays flat?](https://pihiker.github.io/#arkpool-stats) A guide to reading the charts on the [ArkPool dashboard](https://arkpool.org/).

- [Can a wallet tool stay offline while the computer stays online?](https://pihiker.github.io/#offline-wallet-check) I tested whether the Linux launcher blocked outbound traffic and what happened when isolation failed.
- [What happens when a mining node loses Tor?](https://pihiker.github.io/#field-note) Losing peers was expected. The traffic capture helped me check whether the node tried a direct connection.
