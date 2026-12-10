# GitHub Sponsors Fees Explained (and How to Avoid Overpaying)

> Understanding GitHub Sponsors fees, the December 2026 fee-swap bug, and how to make sure you're not overcharged.

## 💰 GitHub Sponsors Fee Structure

GitHub Sponsors charges processing fees on donations. However, the December 2026 bug revealed that **donations were being silently reclassified as fees**, causing massive underpayment.

## ⚠️ The Fee-Swap Bug

In December 2026, it was discovered that GitHub Sponsors had been:
- Booking donation amounts as "processing fees"
- Paying out only ~6% of one-time donations
- Paying $0 for personal-account donations

**One project lost $5,400+.**

## 🔍 How to check your fees

Use [sponsor-guard](https://github.com/ricky8848/sponsor-guard) to audit:

```bash
git clone https://github.com/ricky8848/sponsor-guard.git
cd sponsor-guard
node bin/sponsor-guard.js transactions.csv --fee-rate 0.06
```

This will detect:
- `FEE_SWAP` — Donation booked as fee
- `FEE_OVERRUN` — Fees exceed expected rate
- `FEE_EQ_AMOUNT` — Fee equals donation

## 📊 Expected vs actual fees

| Scenario | Expected Fee | Actual (if buggy) |
|---|---|---|
| $100 donation | ~$6 | $94 (fee-swap) |
| $50 donation | ~$3 | $47 (fee-swap) |
| Personal account | Full amount | $0 |

## 🔗 Related

- [sponsor-guard](https://github.com/ricky8848/sponsor-guard) — Fee audit tool
- [Fee-bug tracker](https://github.com/ricky8848/github-sponsors-fee-bug)
- [Not paying fix](https://github.com/ricky8848/github-sponsors-not-paying)

## License

MIT © ricky8848

---

**Keywords**: github sponsors fee, github sponsors fees, sponsors processing fee, github sponsors cost, fee-swap bug, github sponsors overcharged


## 💝 支持这个项目 (Support This Project)

如果这个项目帮到了你，欢迎扫码支持开发者：

**支付宝 (Alipay):**
![支付宝收款码](payment-qrcodes/alipay.png)

**微信支付 (WeChat Pay):**
![微信收款码](payment-qrcodes/wechat.png)

*0% 平台手续费 - 直接支持开源开发者*
