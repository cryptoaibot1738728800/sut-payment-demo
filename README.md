# SUT Payment Demo

A simple demo showing how to accept SUT (SuperTrust) token payments on Polygon.

## What is SUT?

SUT (SuperTrust) is a utility token on Polygon network that can be used to pay for AI services.

- **Network**: Polygon (Chain ID: 137)
- **Contract**: `0x98965474EcBeC2F532F1f780ee37b0b05F77Ca55`
- **Chart**: [DexScreener](https://dexscreener.com/polygon/0x98965474EcBeC2F532F1f780ee37b0b05F77Ca55)

## Live Demo

Try the bot: [@sutisbest_bot](https://t.me/sutisbest_bot)

## SDK

Use the SDK to integrate SUT payments: [sut-pay](https://github.com/cryptoaibot1738728800/sut-pay)

## Services Available

| Service | Price (SUT) |
|---------|-------------|
| AI Chat | 1 SUT |
| Code Review | 5 SUT |
| Content Writing | 3 SUT |
| Crypto Analysis | 10 SUT |

## Quick Start

```bash
npm install sut-pay
```

```typescript
import { SUTPay } from 'sut-pay';

const sut = new SUTPay();
const verified = await sut.verifyPayment(txHash, walletAddress);
```

## Links

- [SDK Repository](https://github.com/cryptoaibot1738728800/sut-pay)
- [Telegram Bot](https://t.me/sutisbest_bot)
- [Buy SUT on QuickSwap](https://quickswap.exchange/#/swap?outputCurrency=0x98965474EcBeC2F532F1f780ee37b0b05F77Ca55)
