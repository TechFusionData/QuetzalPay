# QuetzalPay

**Accept USDC payments instantly — built for Guatemala's merchants and tourism economy.**

## The Problem

Guatemala receives over 2.5 million tourists annually, and small businesses in tourist hubs like Antigua, Lake Atitlán, and Flores increasingly serve international visitors. These merchants face:

- **High card processing fees** (3-5%) that eat into thin margins
- **Currency conversion friction** — tourists pay in USD or card, merchants operate in Quetzales
- **Limited digital payment options** — many small vendors are cash-only because traditional POS systems are too expensive
- **Remittance costs** — Guatemala received $18B+ in remittances in 2024, with 6-8% fees through traditional channels

## The Solution

QuetzalPay is a simple, mobile-first payment tool that lets any merchant accept USDC stablecoin payments on Solana:

1. **Merchant enters amount in Quetzales (GTQ)** — the currency they think in
2. **App converts to USDC** at real-time exchange rates
3. **QR code is generated** — customer scans with any Solana wallet
4. **Payment confirms in ~400ms** with fees under $0.001
5. **Merchant sees confirmation** with full transaction receipt

No crypto knowledge needed on the merchant side. No hardware. No monthly fees. Just a phone and a browser.

## Tech Stack

- **Blockchain**: Solana (devnet for demo, mainnet-beta for production)
- **Stablecoin**: USDC via Circle
- **Payment Protocol**: Solana Pay (standard QR-based payment URLs)
- **Frontend**: Vanilla HTML/CSS/JS — zero dependencies, works on any device
- **Exchange Rates**: CoinGecko API (production: aggregated FX feeds)

## Why Solana + USDC

- **Transaction fees**: ~$0.001 per payment (vs 3-5% for card processors)
- **Speed**: ~400ms finality (vs days for international card settlements)
- **USDC stability**: 1:1 USD peg eliminates crypto volatility concerns
- **No infrastructure required**: Works on any smartphone with a browser

## Why Guatemala

- **$18B+ annual remittance market** — second largest in Central America relative to GDP
- **2.5M+ tourists/year** — growing international visitor economy
- **Mobile-first population** — high smartphone penetration, low banking penetration
- **Emerging market** — underserved by existing fintech solutions
- **Real testing ground** — founder is based in Guatemala and can validate with local merchants

## Roadmap

### Phase 1: MVP (Current)
- [x] Merchant payment interface (GTQ → USDC conversion)
- [x] QR code generation (Solana Pay standard)
- [x] Transaction history and dashboard
- [x] Mobile-responsive design
- [ ] Connect to Solana mainnet with real wallet

### Phase 2: Merchant Onboarding
- [ ] Merchant registration and wallet creation (Circle Programmable Wallets)
- [ ] USDC → GTQ off-ramp integration
- [ ] Multi-language support (Spanish/English)
- [ ] Merchant analytics dashboard

### Phase 3: Consumer Features
- [ ] Person-to-person USDC transfers (remittance use case)
- [ ] Recurring payment support
- [ ] Integration with Circle CCTP for cross-chain payments

## Built By

A developer based in Guatemala, building tools for the local economy using open-source blockchain infrastructure.

## License

MIT
