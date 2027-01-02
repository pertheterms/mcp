# PerTheTerms MCP Server (Canada)

[![mcptry](https://mcptry.com/badge/com.pertheterms/canadian-finance)](https://mcptry.com/servers/com.pertheterms/canadian-finance)

Remote Model Context Protocol (MCP) server exposing verified Canadian personal-finance data, deterministic rewards/tax calculators, and optional OAuth 2.1 wallet access.

- **Server version:** `1.2.0`
- **MCP protocol version:** `2025-11-25` (supported: `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`; stateless `2026-07-28` clients use `server/discover`)
- **Public endpoint (no auth required):** `https://pertheterms.com/mcp`
- **Personal wallet endpoint (OAuth 2.1 PKCE):** `https://pertheterms.com/mcp/personal`
- **Generated source:** `scripts/build_mcp_public_kit.mjs` (do not hand-edit)

## Live Endpoints

| Surface | URL | Auth |
| --- | --- | --- |
| Public MCP (Streamable HTTP) | https://pertheterms.com/mcp | None (read-only, capped results) |
| Personal Wallet MCP (Streamable HTTP) | https://pertheterms.com/mcp/personal | OAuth 2.1 PKCE or Bearer (`wallet:read`, `wallet:write`) |
| MCP Server Card | https://pertheterms.com/.well-known/mcp/server-card.json | None |
| OpenAPI Spec | https://pertheterms.com/openapi.json | None |
| LLM Guide | https://pertheterms.com/llms.txt | None |
| Full LLM Reference | https://pertheterms.com/llms-full.txt | None |
| Data API Docs | https://intelligence.pertheterms.com/docs/ | None (docs) |
| 2027 Fee Changes Tracker | https://pertheterms.com/fee-changes | None |

## Verified Canadian Coverage

All counts are computed directly from the live PerTheTerms catalogue snapshot.

| Dataset | Count | Notes |
| --- | --- | --- |
| Financial institutions | 74 | Banks, credit unions, digital banks, issuers, and brokerages |
| Credit cards | 257 | Issuer directory count (262 total rows incl. discontinued/variants) |
| Bank accounts | 195 | Chequing and savings schedules in institution hubs |
| Retail brokerages | 18 | Plus 15 robo/workplace schedules |
| Telecom plans | 113 | Mobile plan pricing snapshots |
| Loyalty programs | 72 | Floor and transfer valuations |
| Municipalities (bill pay) | 49 | Property tax and municipal payment rails |
| Utilities (bill pay) | 36 | Hydro, gas, and water payment rails |
| Interactive widgets | 27 | Embed-free Canadian finance calculators on pertheterms.com |
| Scheduled 2027 fee changes | 11 | Primary-source-verified increases listed on `/fee-changes` |
| Credit score access services | 8 | Bureau, cadence, and fee disclosures |

## Quick Start

### Claude Code

```bash
claude mcp add --transport http pertheterms https://pertheterms.com/mcp
```

### Generic Streamable HTTP Client (Claude Desktop, Antigravity, MCP Hosts)

```json
{
  "mcpServers": {
    "pertheterms": {
      "type": "streamable-http",
      "url": "https://pertheterms.com/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pertheterms": {
      "url": "https://pertheterms.com/mcp"
    }
  }
}
```

### ChatGPT / Custom OAuth Connectors

- For public read-only Canadian product lookups, connect `https://pertheterms.com/mcp` with no authentication.
- For personal wallet analysis and statement backfill, connect `https://pertheterms.com/mcp/personal` using the host's OAuth 2.1 PKCE browser sign-in flow. Never paste credentials or keys into chat.

### Smoke Test (`curl`)

```bash
curl -sS https://pertheterms.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

### Public Read-Only Tools (7)

Available at `https://pertheterms.com/mcp` with no authentication. Queries are capped to protect catalogue integrity.

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `search_products` | `kind`*, `query`*, `limit` | Search PerTheTerms verified Canadian financial products (credit cards, bank accounts, retail/workplace brokers, telecom plans, points programs, or subscriptions). Returns at most 10 typed, evidence-tagged matches with canonical URLs. |
| `get_rate_changes` | `query`*, `limit` | Find verified Canadian rate and fee changes by product, issuer or field. Returns up to 10 product records. Statement months depend on the customer and observation dates are not effective dates. Use change_id to group affected products. |
| `get_product_details` | `kind`*, `id_or_name`* | Resolve one Canadian financial product. Cards and accounts include confirmed perks, conditions and dated rate or fee changes. Card fee rebates are separate. Avoid double-counting the same benefit. Empty perks do not prove absence. If found is false, search again or ask which ID to use. Insurance null means evidence is missing. Use travel_medical_by_age for trip length. The headline days are the maximum. Welcome values are estimates. credit_score_access describes free issuer access, never a personal score or payment reporting. Null means no verified match. |
| `at_checkout` | `merchant_or_category`*, `held_cards`, `valuation_mode`, `province` | Get the exact 3-step Canadian checkout stack for a retailer or spending category (e.g. "Swiss Chalet", "Costco", "Esso", "Uber Eats", "Groceries", "Childcare"): online portal flags (Rakuten/Aeroplan eStore), standing loyalty/membership stacks, and best credit card (from optional held_cards + market best + non-Amex backup). |
| `find_active_promos` | `silo`*, `amount_cad`, `monthly_spend_cad`, `limit` | Find top active Canadian promotions across Brokers (transfer matches net of transfer-out fees), Credit Cards (welcome offers net of Year-1 fees), or Banking (chequing cash & HISA promos). |
| `estimate_canadian_benefits` | `province`, `income_cad`*, `spouse_income_cad`, `kids_under_6`, `kids_6_to_17`, `age`, `first_time_home_buyer`, `rrsp_contribution_cad` | Estimate 2026 Canadian federal benefits and tax leverage (CCB, GST/HST Credit, OAS & clawback, CESG education grant, FHSA tax savings, marginal tax rate, and true effective RRSP return including restored benefits) using CRA/ESDC statutory parameters. |
| `compare_bill_payment` | `bill_type`*, `annual_amount_cad`*, `biller`, `municipality`, `held_cards` | Compare Canadian payment rails for property taxes, water, hydro, natural gas utilities (e.g. Enova Power, Toronto Hydro, Enbridge Gas, BC Hydro, Alectra), or telecom bills: bank bill pay vs fee-free Canadian Tire Triangle online bill pay (1.0% World Elite / 0.5% standard) vs exact CITED biller credit-card portals vs Chexy (1.75%). |

### Personal Wallet Read Tools (5)

Available at `https://pertheterms.com/mcp/personal` with OAuth scope `wallet:read`.

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `get_my_wallet_summary` | none | Read a compact summary of the signed-in user's PerTheTerms wallet: held cards (with opened/renewal dates & limits), bank accounts & balances, brokerage accounts, other assets (home, rental properties & carrying costs, vehicles), points balances, telecom plans, loyalty statuses, delivery-loyalty links, closed/historical account archive, loans/APRs, monthly spending, fixed bills, subscriptions, payroll/bonus/DB pension/side income, RRSP/TFSA room, active promotions, and a prioritized wallet_gaps list for guided follow-up questions. |
| `at_checkout_for_me` | `merchant_or_category`*, `valuation_mode` | Compute the exact 3-step Canadian checkout stack (portals, loyalty/memberships, delivery-loyalty link status, fuel stacks, and best card to tap) personalized to the signed-in user's ACTUAL held cards, memberships, loyalty accounts, delivery links, and province. |
| `get_my_next_moves` | `valuation_mode` | Run the PerTheTerms recommendation engine for the signed-in user: ranks high-APR debt payoff, direct-deposit payroll sweeps, $0-fee bank + portal stacks, idle cash HISA sweeps, FX-aware USD subscription swaps, merchant MCC card swaps, rental & home property-tax/condo bill-pay optimization, owned perks & net bundle discounts, layered card welcome + 3rd-party portal offers (including sole-prop business cards and active multi-issuer rotation), ultra-quick savings/youth/2-player spouse referral loops, gift card arbitrage with Insurance Trap Guard, RRSP/FHSA/CESG tax & benefit leverage, and 2-player totals. |
| `get_my_promo_deadlines` | none | List the signed-in user's active enrolled promotion deadlines across Brokers, Credit Cards, and Banking (spend cutoffs, qualifying deadlines, hold-until unlock dates, expected payouts, and 11-month Year-2 annual fee renewal checks), plus per-account issuer lifecycle clocks (safe-to-close, next-eligible cooldowns, forfeiture mode) and spend-capacity bill-routing MSR bridge math. |
| `check_my_embedded_coverage` | `coverage`* | Check which credit cards in the signed-in user's wallet provide a specific embedded insurance coverage (travel medical, trip cancellation, car rental CDW, mobile device, extended warranty, or purchase protection). |

### Personal Wallet Write Tools (7)

Available at `https://pertheterms.com/mcp/personal` with OAuth scope `wallet:write`. Every mutation records a rollback snapshot (20-version history).

| Tool | Parameters (`*` required) | Description |
| --- | --- | --- |
| `upsert_my_expenses` | `spend_monthly_cad`, `fixed_bills_monthly_cad`, `expense_assignments`, `subscriptions` | Safely upsert or backfill the signed-in user's monthly spending categories, fixed bills, card/bank payment assignments, statement-verified earn rates, retailers, and subscriptions (including CAD/USD billing currency and bundle links like Prime -> DashPass or Koodo Stream+). Additive merge with 20-version kv_hist rollback; ideal for zero-Plaid statement backfills. |
| `update_my_profile_fields` | `province`, `marital_status`, `birth_year`, `direct_deposit`, `personal_income_cad`, `spouse_income_cad`, `household_income_cad`, `rrsp_room_cad`, `tfsa_room_cad`, `home_status`, `first_time_home_buyer`, `kids_count`, `open_to_new_cards`, `card_pace`, `self_employed_status`, `trips_per_year`, `airline_preference`, `fee_tolerance`, `wealthsimple_tier` | Safely update typed Profile planning fields (province, marital status, birth year, income, direct deposit, RRSP/TFSA room, home status, first-time buyer flag, kids count, card pace, self-employment status, travel trips/airline, fee tolerance, or Wealthsimple tier) without overwriting other fields. |
| `add_my_accounts` | `card_ids`, `cards`, `bank_ids`, `bank_accounts`, `brokerage_accounts`, `other_assets`, `points_names`, `points_accounts`, `telecom_plans`, `loyalty_statuses`, `delivery_loyalty_links`, `closed_accounts` | Add or update verified Canadian credit cards (including opened/renewal dates, credit limits, balances, ownership, and fee waivers), bank accounts (with balances, direct deposit, opened date, and solo/joint ownership), brokerage/workplace accounts (TFSA, RRSP, FHSA, RESP, Margin, Pension, etc.), other assets (home, rental properties with carrying costs, vehicles), points programs, telecom plans/carriers, loyalty/status tiers, delivery-loyalty app links, and historical/closed accounts (into wallet.archive for cooldown & past-client tracking). Additive merge with kv_hist rollback. |
| `remove_or_archive_account` | `action`*, `items`* | Surgically archive a closed active account (moving it into wallet.archive with a closed date for promo cooldown tracking) or remove up to 5 mistaken individual wallet entries per call (active account, other asset, telecom plan, loan, subscription, or archived entry). Always logs prior state into kv_hist (20-version rollback). Never allows bulk wipes or account deletion. |
| `upsert_my_income` | `annual_salary_cad`, `pay_frequency`, `province`, `bonus_cad`, `bonus_pct`, `bonus_frequency`, `employee_rpp_pct`, `employer_plan_type`, `employer_match_pct`, `employer_match_cap_pct`, `employer_fixed_pct`, `employer_db_pct`, `db_pension_adjustment_cad`, `union_dues_per_pay_cad`, `side_income_gross_cad`, `side_income_expenses_cad`, `direct_deposit` | Safely upsert the signed-in user's Canadian payroll income, pay frequency, bonus structure, workplace RRSP/defined-benefit (DB) pension & T4 Box 52 PA, union dues, and side/self-employment income into wallet.income (and sync total earned income & direct deposit to Profile). Additive with kv_hist rollback. |
| `upsert_my_loans` | `loans`* | Safely upsert mortgages, HELOCs, lines of credit (LOCs), auto loans, student loans, or carried card balances into wallet.loans so high-APR debt hurdles and payoff priorities are accurately calculated. Additive match-or-insert with kv_hist rollback. |
| `track_my_promotions` | `card_promos`, `bank_promos`, `broker_promos`, `home_play_marks` | Enroll or update status on Credit Card promotions (wallet.cpromos), Bank account promotions (wallet.bapromos), Broker transfer-match promotions (wallet.bpromos), or recommendation marks (wallet.ont: done, inflight, dismissed). Keeps Active Harvest deadlines and recommendations synchronized. |

## Built-In Prompts (4)

| Prompt | Arguments (`*` required) | Description |
| --- | --- | --- |
| `build_wallet_from_emails_and_drive` | `focus` | Trawl the user's connected Gmail, Google Drive, or pasted statements for Canadian active and historical accounts (credit cards, banks, brokerages, telecom, loans, T4/pay stubs, subscriptions), confirm matches, save to PerTheTerms, and interview the user on remaining high-impact gaps. |
| `interview_fill_wallet_gaps` | none | Read the user's PerTheTerms wallet and wallet_gaps, interview them 2 to 3 targeted questions at a time to fill the highest-dollar missing inputs, save confirmed answers, and run get_my_next_moves. |
| `statement_expense_backfill` | none | Extract monthly spending categories, fixed bills, card payment assignments, statement-verified earn rates, and CAD/USD subscriptions from pasted or attached statements and save them to PerTheTerms. |
| `table_stakes_and_checkout_audit` | `valuation_mode` | Audit the user's PerTheTerms wallet for ranked Year-1 CAD wins (Table Stakes), upcoming promo deadlines, unlinked delivery/loyalty stacks, and embedded card insurance coverage. |

## Data Provenance & Security

- **Evidence tags:** Every numeric value carries a tag (`CITED`, `ESTIMATE`, or `REPORTED`). Missing values are surfaced explicitly rather than invented.
- **Primary sources:** Issuer terms PDFs, fee schedules, and official announcements are the primary record.
- **Public caps:** Public search and lookup tools return bounded result sets (max 10 items per query) rather than bulk database dumps.
- **OAuth isolation:** Personal wallet endpoints isolate per-user storage via OAuth 2.1 PKCE (`wallet:read` / `wallet:write`). MCP tools never expose R2 policy vaults, Plaid/SnapTrade credentials, or destructive account wipes.
- **Privacy and terms:** [Privacy Policy](https://pertheterms.com/privacy) | [Terms of Use](https://pertheterms.com/terms)

## License

The public MCP wrapper manifest (`server.json`), README, and integration docs in this repository are licensed under the [MIT License](LICENSE). Underlying PerTheTerms site content, calculations, and database remain subject to the [PerTheTerms Terms of Use](https://pertheterms.com/terms).
