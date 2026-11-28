# DecentEscrow — Listing Naming Convention (retired Optimism history)

> **Retired.** Everything in the Decent ecosystem now runs on Base. This page
> records the v1 Optimism listing scan, which is no longer used. Current
> Supporter purchases use the configured Base DecentEscrow
> [`0x31b07b83e99A9bdF379bf40225b8A80d3804C89d`](https://basescan.org/address/0x31b07b83e99A9bdF379bf40225b8A80d3804C89d)
> with Base USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`; see
> [SUPPORTER-RELEASES.md](./SUPPORTER-RELEASES.md).

## Overview

The v1 `AboutModal` in DecentHead dynamically scanned all listings on the retired Optimism [DecentEscrow](https://optimistic.etherscan.io/address/0x23A457AD3C33d68E4fAd2FCa7c5d9a511E0C350e) and displayed any listing whose `note` field contained the string `"DecentHead"` (case-insensitive).

This means **no code changes are required** to add new editions, test listings, or price tiers — simply create a new escrow listing with a compliant note and it will appear in the modal automatically.

## Naming Convention

All DecentHead escrow listings **MUST** have a note containing `"DecentHead"` for the modal filter to pick them up.

### ✅ Valid Examples

| Note | Appears in Modal? |
|------|-------------------|
| `DecentHead v1.0.0 Supporter DNFT` | ✅ Yes |
| `DecentHead v2.0.0` | ✅ Yes |
| `DecentHead v1.0.0 Test - $1` | ✅ Yes |
| `decenthead early access` | ✅ Yes (case-insensitive match) |

### ❌ Invalid Examples

| Note | Appears in Modal? |
|------|-------------------|
| `Decent Head v1.0.0` | ❌ No — note the space between "Decent" and "Head" |
| `DNFT Supporter` | ❌ No — does not contain "DecentHead" |
| `""` (empty) | ❌ No — empty notes are excluded |

## Filter Logic

A listing is shown in the modal if **all** of the following are true:

1. `listing.active === true`
2. `listing.available > 0` (not sold out)
3. `listing.note.toLowerCase().includes('decenthead')`

## Listing Lifecycle in the Modal

| Scenario | Modal Behaviour |
|----------|-----------------|
| New listing created with valid note | Appears automatically on next modal open |
| Supply decrements after a sale | Available count updates live after purchase |
| Listing sells out (`available === 0`) | Disappears from the modal automatically |
| Listing deactivated (`active === false`) | Disappears from the modal automatically |
| No active DecentHead listings | Modal shows "No editions currently listed — check back soon." |

## Retired Contract Details (Optimism, not used)

| Item | Value |
|------|-------|
| Network | Optimism Mainnet (Chain ID 10) |
| Escrow Address | `0x23A457AD3C33d68E4fAd2FCa7c5d9a511E0C350e` |
| Payment Token (USDC) | `0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85` |
| ABI methods used | `nextListingId()`, `getListing(uint256)`, `purchaseWithToken(uint256, uint256)` |

## Retired Optimism Listings

| Listing ID | Note | Price |
|------------|------|-------|
| 0 | `DecentHead v1.0.0 Supporter DNFT` | $100 USDC |
| 1 | `DecentHead v1.0.0 Test - $1` | $1 USDC |
