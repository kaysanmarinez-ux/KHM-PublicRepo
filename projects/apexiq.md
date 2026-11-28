# ApexIQ

A training workspace that combines lift logging, exercise ranking, jump review, and progress tracking for athletes.

## Try it

Open the [public demo](https://apexiq-editorial-remix.kaysan-marinez.chatgpt.site/demo). Log a sample lift, open **Exercise Ranks**, then compare strength and bodyweight trends in **Progress**. The demo keeps changes in its sample workspace.

Personal accounts on Editorial Remix depend on a Google sign-in service that is currently unavailable.

## Implementation

- The React and TypeScript workspace combines lift history, exercise tiers, jump reviews, and athlete metrics.
- The ranking logic translates logged sets into comparable strength estimates and progress toward the next tier.
- The account-backed implementation separates athlete records and media storage from the demo. It uses Cloudflare D1 and R2 alongside Supabase-backed Google sign-in.

## Dashboard variants

The sample athlete login is `kaysan@apexiq.app` with password `ApexDemo2026!`.

| App | What to explore |
| --- | --- |
| [Classic](https://apexiq-classic.kaysan-marinez.chatgpt.site/) | Early browser-based lift logging and jump review |
| [Performance OS](https://apexiq-performance-os.kaysan-marinez.chatgpt.site/) | Original workspace layout |
| [Night Stadium](https://apexiq-night-stadium.kaysan-marinez.chatgpt.site/) | Dark layout with high-contrast performance metrics |
| [Kinetic Editorial](https://apexiq-kinetic-editorial.kaysan-marinez.chatgpt.site/) | Editorial type, motion, and compact performance cards |
| [Precision Monolith](https://apexiq-precision-monolith.kaysan-marinez.chatgpt.site/) | A compact dashboard that emphasizes aligned metrics |
| [Material Motion](https://apexiq-material-motion.kaysan-marinez.chatgpt.site/) | A material-inspired dashboard with the same sample athlete login |

[Back to the portfolio](../README.md)
