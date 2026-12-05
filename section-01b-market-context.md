# Market Context Rotation

**Status:** Implemented, optional and permission-controlled  
**Parent module:** [Payment Control Room](section-01-payment-control-room.md)

## Question answered

Can a shared finance display periodically show a compact market snapshot without replacing its primary operational purpose?

## Input

Four externally sourced market series: a local currency rate, 18-karat gold, global gold ounce, and Brent oil. The application caches recent values and can display the last successful snapshot when the provider is temporarily unavailable.

## User action

An administrator grants a dedicated permission and configures display duration and interval. A permitted viewer can manually switch between the queue trend and market rates or return to automatic rotation.

## Decision enabled

This is context, not a trading or treasury recommendation. It lets a wallboard temporarily surface selected indicators while retaining the payment queue as its default view.

## Connections

Configuration is managed through [Access Administration](section-07-access-administration.md). The feature is isolated from payment and liquidity calculations.

## Synthetic scenario

**Synthetic data:** Every five minutes, the bottom strip shows four example rates for twenty seconds. A permitted user manually opens the rate strip during a discussion, then selects automatic mode so the operational trend returns.

