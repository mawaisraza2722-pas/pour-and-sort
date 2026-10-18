# Pour & Sort - Payment Guide

Is zip mein do build hain:

| Build | File | Kab use karein |
|---|---|---|
| **Play Store build** | `index.html` | Google Play par jane wala app. Payment sirf **Google Play Billing** se (`PAYMENT_MODE = 'play'`). |
| **Direct build** | `direct/index.html` | Aapki website ya direct APK. Easypaisa, JazzCash aur baaki methods **aapke payment server** se (`PAYMENT_MODE = 'direct'`). |

**Zaroori:** Play Store par jane wale app mein direct build mat daalein. Google ki policy ke mutabiq Play Store app mein digital items ke liye Google Play Billing hi use hona chahiye (alternative billing sirf Google ke programs ke andar). Dono builds ko alag rakhein.

---

## 1. Settings (script ke upar constants)

`index.html` / `direct/index.html` mein `PURCHASE` wale script ke shuru mein:

```js
const VERIFY_URL     = '';        // Play build: optional server jo Google Play purchase token verify kare
const PAYMENT_MODE   = 'play';    // 'play' ya 'direct'
const DIRECT_API_URL = '';        // direct build: jaise 'https://pay.yourgame.com/api'
```

`direct/index.html` mein `PAYMENT_MODE` pehle se `'direct'` hai. `DIRECT_API_URL` mein apna server ka link daalein. Jab tak ye khali hai, Pay dabane par "payment server not connected" ka message aata hai aur **kuch free nahi milta**.

---

## 2. Direct build: server API (aapko banana hai)

Client sirf ye 4 calls karta hai. Server hi paisa leta hai aur batata hai ki payment hui ya nahi.

### `GET /payments/prices?country=PK`
```json
{ "prices": { "coins_500": { "currency": "PKR", "amount": "299" } } }
```
Game ye prices dikhata hai ("Prices from the payment server"). **Asli charge isi price list se hona chahiye.**

### `POST /payments/create`
```json
{ "orderId": "o_abc123", "productId": "coins_500", "method": "easypaisa",
   "account": "03001234567", "country": "PK", "playerId": "d_xxx" }
```
`method`: `easypaisa`, `jazzcash`, `card`, `paypal`, `upi`, `bkash`, `nagad`, `gopay`, `ovo`, `dana`, `gcash`, `maya`, `mpesa`, `pix`, `stcpay`, `mada`.
Jawab:
```json
{ "status": "pending", "message": "Approve the request in your wallet app", "redirectUrl": null }
```
- Kisi wajah se fail ho to HTTP 4xx aur `{ "status": "failed", "message": "..." }`.
- Card/PayPal ke liye `redirectUrl` do; game use naye tab mein kholta hai.

### `GET /payments/status?orderId=o_abc123&playerId=d_xxx`
```json
{ "status": "pending" }   // ya "paid", "failed", "expired"
```
Game har 3 second poll karta hai (max 3 minute). Band hone par agle launch par ek baar phir check karta hai.

### `GET /payments/restore?playerId=d_xxx`
```json
{ "owned": ["special_noads", "special_all_bottles"] }
```
Sirf **one-time** products (Remove Ads, Unlock All Bottles, Starter Offer).

---

## 3. Security checklist (zaroor)

1. **Amount server decide kare.** Client se aaya price kabhi mat maano; `productId` se apni price list se amount nikalo.
2. **Keys client mein nahi.** Easypaisa/JazzCash ki merchant keys sirf server par.
3. **Status sirf provider ke confirmation se `paid` ho** (provider ka callback/webhook, signature verify karke), client ke kehne se nahi.
4. **`orderId` idempotent rakho.** Ek order sirf ek baar `paid` ho. Game bhi ek order ka grant ek hi baar deta hai.
5. **Refund / chargeback** ka record rakho aur support ke liye logs.
6. **Rate limit** lagao (`create` aur `status` par).
7. Production se pehle provider ke **sandbox** mein poora flow test karo.

Easypaisa aur JazzCash ke liye aapko unka **merchant account** chahiye (ya koi payment aggregator jo dono ko support kare). Unki exact API details unki official documentation se lein; ye game un par depend nahi karta, sirf upar wali 4 calls se baat karta hai.

---

## 4. Play build: Google Play Console

1. Game ko Android app mein badlo (Trusted Web Activity ya Capacitor).
2. Play Console > Monetize > **In-app products**: niche table ke **Product ID** bilkul wahi banao.
   - `consumable` wale: consumable. `one-time` wale: one-time (non-consumable). `soon` wale abhi mat banao.
3. Har product ka price country-wise set karo (PKR sahit local prices).
4. App ke andar game khud `getDigitalGoodsService` se asli local prices uthata hai.
5. Safe rakhne ke liye `VERIFY_URL` par ek server rakho jo Google Play Developer API se purchase token verify kare, tabhi grant ho.

---

## 5. Product list (47 products)

| Product ID | Name | Sample USD | Type | Gives |
|---|---|---|---|---|
| `coins_100` | 100 Coins | $0.49 | consumable | 100 coins |
| `coins_500` | 500 Coins | $0.99 | consumable | 500 coins |
| `coins_1000` | 1,000 Coins | $1.99 | consumable | 1100 coins |
| `coins_2500` | 2,500 Coins | $3.99 | consumable | 3000 coins |
| `coins_5000` | 5,000 Coins | $6.99 | consumable | 6500 coins |
| `coins_10000` | 10,000 Coins | $11.99 | consumable | 15000 coins |
| `coins_25000` | 25,000 Coins | $24.99 | consumable | 40000 coins |
| `pu_hint_x2` | Hint ×2 | $0.49 | consumable | hint x2 |
| `pu_hint_x10` | Hint ×10 | $1.99 | consumable | hint x10 |
| `pu_key_x2` | Key ×2 | $0.49 | consumable | key x2 |
| `pu_key_x10` | Key ×10 | $1.99 | consumable | key x10 |
| `pu_flame_x2` | Flame ×2 | $0.49 | consumable | flame x2 |
| `pu_flame_x10` | Flame ×10 | $1.99 | consumable | flame x10 |
| `pu_bomb_x2` | Bomb ×2 | $0.99 | consumable | bomb x2 |
| `pu_bomb_x10` | Bomb ×10 | $3.99 | consumable | bomb x10 |
| `pu_moves_x2` | Extra Moves (+5) ×2 | $0.49 | consumable | moves x2 |
| `pu_moves_x10` | Extra Moves (+5) ×10 | $1.99 | consumable | moves x10 |
| `pu_magnet_x2` | Magnet ×2 | $0.99 | consumable | magnet x2 |
| `pu_magnet_x10` | Magnet ×10 | $3.99 | consumable | magnet x10 |
| `pu_sort_x2` | Sort ×2 | $0.49 | consumable | sort x2 |
| `pu_sort_x10` | Sort ×10 | $1.99 | consumable | sort x10 |
| `pu_hint3_x2` | Hint+ ×2 | $0.99 | consumable | hint3 x2 |
| `pu_hint3_x10` | Hint+ ×10 | $3.99 | consumable | hint3 x10 |
| `pu_reveal_x2` | Reveal ×2 | $0.49 | consumable | reveal x2 |
| `pu_reveal_x10` | Reveal ×10 | $1.99 | consumable | reveal x10 |
| `pu_freeze_x2` | Freeze Time ×2 | $0.49 | consumable | freeze x2 |
| `pu_freeze_x10` | Freeze Time ×10 | $1.99 | consumable | freeze x10 |
| `tool_bottle_x2` | Extra Bottle ×2 | $0.49 | consumable | bottle x2 |
| `tool_bottle_x10` | Extra Bottle ×10 | $1.99 | consumable | bottle x10 |
| `tool_shuffle_x2` | Shuffle ×2 | $0.49 | consumable | shuffle x2 |
| `tool_shuffle_x10` | Shuffle ×10 | $1.99 | consumable | shuffle x10 |
| `tools_combo` | Tools Combo | $1.99 | consumable | bottle x10, shuffle x10 |
| `bundle_mega_x10` | Mega: All Power-ups ×10 | $7.99 | consumable | hint x10, key x10, flame x10, bomb x10, moves x10, magnet x10, sort x10, hint3 x10, reveal x10, freeze x10, bottle x10, shuffle x10 |
| `bundle_all_x2` | All Power-ups ×2 | $2.49 | consumable | hint x2, key x2, flame x2, bomb x2, moves x2, magnet x2, sort x2, hint3 x2, reveal x2, freeze x2, bottle x2, shuffle x2 |
| `bundle_starter` | Starter Power Pack | $1.99 | consumable | hint x5, key x3, flame x3, bomb x2 |
| `bundle_booster` | Booster Pack | $2.99 | consumable | shuffle x5, sort x5, reveal x5 |
| `bundle_boss` | Boss Pack | $2.99 | consumable | bomb x5, bottle x5, moves x5 |
| `bundle_hint50` | Hint Mega Pack | $3.99 | consumable | hint x50 |
| `special_noads` | Remove Ads | $3.99 | one-time | flag: noads |
| `special_vip_weekly` | VIP Pass (weekly) | $2.99 | soon | - |
| `special_vip_monthly` | VIP Pass (monthly) | $7.99 | soon | - |
| `special_all_bottles` | Unlock All Bottles | $3.99 | one-time | flag: skins |
| `special_premium_bottle` | Premium Bottle | $0.99 | soon | - |
| `special_continue_x5` | Continue Tokens ×5 | $0.99 | soon | - |
| `deal_starter` | Starter Offer | $0.99 | one-time | 1000 coins, hint x5, bomb x3 |
| `deal_daily_0` | Today's Deal: Coins + Magnets | $1.49 | consumable | 2500 coins, magnet x3 |
| `deal_piggy` | Piggy Bank | $2.99 | soon | - |

Notes:
- "first purchase bonus": pehli purchase jisme coins ho, uske coins double ho jate hain (game khud karta hai).
- `soon` wale products ke features abhi game mein nahi hain (VIP Pass, Premium Bottle, Continue Tokens, Piggy Bank).
