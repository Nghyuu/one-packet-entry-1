# One Packet, One Genius Upgrade

[![make.fun bounty](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)
[![rank](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/Nghyuu/one-packet-entry-1/rank.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)
[![reward](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040/Nghyuu/one-packet-entry-1/reward.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-2ed9c040)

One English sentence naming the single best real-world upgrade that turns a packet of instant noodles into a restaurant-grade bowl: sizzling shallot-garlic oil, fried golden and sweet, poured over the hot noodles.

## Run

Requires Node.js 22.18 or newer (TypeScript type stripping) or any runtime that can execute `main.ts`.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/one-packet-out node main.ts
cat /tmp/one-packet-out/entry.txt
```

The program writes the sentence as UTF-8 to `$MAKEFUN_OUTPUT_DIR/entry.txt` and throws if `MAKEFUN_OUTPUT_DIR` is not set.
