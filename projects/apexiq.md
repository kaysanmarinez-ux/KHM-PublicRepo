# ApexIQ

A training workspace that combines lift logging, exercise ranking, jump review, and progress tracking for athletes.

## Try it

Open the [public demo](https://apexiq-editorial-remix.kaysan-marinez.chatgpt.site/demo). Log a sample lift, open **Exercise Ranks**, then compare strength and bodyweight trends in **Progress**. The demo keeps changes in its sample workspace.

## Implementation

- The React and TypeScript workspace combines lift history, exercise tiers, jump reviews, and athlete metrics.
- The ranking logic translates logged sets into comparable strength estimates and progress toward the next tier.
- The account-backed implementation separates athlete records and media storage from the demo. It uses Cloudflare D1 and R2 alongside Supabase-backed Google sign-in.

## Design studies

[Performance OS](https://apexiq-performance-os.kaysan-marinez.chatgpt.site/) explores the original workspace layout. [Night Stadium](https://apexiq-night-stadium.kaysan-marinez.chatgpt.site/) explores the same training tasks through a darker, high-contrast design. Other studies explore editorial motion, compact metrics, and a material-inspired interface.

[Back to the portfolio](../README.md)
