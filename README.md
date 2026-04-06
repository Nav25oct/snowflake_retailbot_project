# snowflake_retailbot_project

# RetailBot — AI Customer Support Agent on Snowflake Cortex

A production-ready AI customer support chatbot built entirely inside Snowflake using Cortex Agent, Cortex Search, Cortex Analyst, and Streamlit in Snowflake. No external APIs, no LangChain, no vector databases — everything runs natively on Snowflake.

## What It Does

RetailBot handles three customer support scenarios through four agent tools:

| Tool | Type | Purpose | Auth Required |
|------|------|---------|---------------|
| `product_knowledge` | Cortex Search (RAG) | Product FAQs, specs, policies, troubleshooting | No |
| `order_tracking` | Cortex Analyst (Text-to-SQL) | Order status, delivery estimates, order history | Yes |
| `request_refund` | Stored Procedure | Submit refund requests with human-in-the-loop review | Yes |
| `verify_customer` | Stored Procedure | Identity verification guardrail (email + phone) | - |

### Identity Verification Guardrail

Two types of users interact with RetailBot:

- **General visitors** — can ask about products, policies, and troubleshooting freely without authentication
- **Account holders** — must verify identity (email + phone) before accessing orders, refunds, or account data

The agent enforces this automatically. Once verified in a conversation, users are not asked again.

## Architecture

```
Customer Question
       |
       v
  [Cortex Agent - RetailBot]
       |
       |--- General question? ---> [Cortex Search Service] ---> Product Docs (40 docs)
       |
       |--- Account-specific? ---> [Verify Customer SP] ---> Customers Table
       |                                |
       |                          Verified? Yes
       |                                |
       |--- Order query? -----------> [Cortex Analyst + Semantic View] ---> Orders/Customers/Products
       |
       |--- Refund request? --------> [Request Refund SP] ---> Refund Requests Table
       |
       v
  [Streamlit in Snowflake - Chat UI]
```

## Production Guardrails

- **Identity Verification** — Email + phone verification before account-specific actions
- **RBAC Roles** — `RETAILBOT_USER_ROLE` (end users) and `RETAILBOT_ADMIN_ROLE` (manage objects, review refunds)
- **Model RBAC** — Controls which Cortex LLM models each role can access
- **Cost Budget** — 10 credits/month limit with auto-revoke at 80% and 100% thresholds, auto-reinstate on new billing cycle
- **Prompt Safety** — Scope restriction, SQL/internals protection, prompt injection defense, PII protection, competitor filtering

## Data

| Table | Rows | Description |
|-------|------|-------------|
| `PRODUCTS` | 20 | Product catalog with specs, pricing, ratings |
| `PRODUCT_DOCS` | 40 | FAQs, policies, troubleshooting guides, specs, comparison guides |
| `CUSTOMERS` | 20 | Customer profiles with email, phone, loyalty tier |
| `ORDERS` | 40 | Order history with status, tracking, delivery dates |
| `REFUND_REQUESTS` | 0 (grows) | Refund tickets created by the agent, reviewed by humans |

## Prerequisites

- Snowflake account with Cortex Agent access
- `ACCOUNTADMIN` role (for initial setup)
- A warehouse (script uses `ANYCUSTOMER_MARKETING_V3_BUILD_WH` — update to yours)

## Quick Start

### 1. Run the master SQL script

Open `scripts/00_RETAILBOT_COMPLETE.sql` in a Snowflake worksheet and run it top-to-bottom. This creates everything: database, tables, data, search service, semantic view, stored procedures, agent, RBAC, and budget.

### 2. Chat with RetailBot via Snowflake Intelligence

The easiest way to interact with RetailBot — no Streamlit deployment needed:

1. Go to [Snowflake Intelligence](https://ai.snowflake.com)
2. Select the **RetailBot** agent from the available agents
3. Start chatting — the full agent with all 4 tools, identity verification, and guardrails works out of the box

> **Note:** Your agent must be created with `CREATE AGENT` (done in Phase 7 of the master script) to appear in Snowflake Intelligence.

### 3. (Optional) Deploy the Streamlit Chat UI

If you prefer a custom chat interface, you can also deploy the included Streamlit app:

```bash
snowsql -q "PUT file:///path/to/scripts/phase6_streamlit/streamlit_app.py @RETAILBOT_DB.SUPPORT.STREAMLIT_STAGE/streamlit/ OVERWRITE=TRUE AUTO_COMPRESS=FALSE;"
snowsql -q "PUT file:///path/to/scripts/phase6_streamlit/environment.yml @RETAILBOT_DB.SUPPORT.STREAMLIT_STAGE/streamlit/ OVERWRITE=TRUE AUTO_COMPRESS=FALSE;"
```

Then open it in Snowsight: **Projects > Streamlit > RETAILBOT_CHAT**

## Project Structure

```
1staiagent/
├── README.md
├── RETAILBOT_BUILD_GUIDE.md
└── scripts/
    ├── 00_RETAILBOT_COMPLETE.sql           # Master script (run this)
    ├── phase1_data/                        # Database, tables, sample data
    ├── phase2_search/                      # Cortex Search Service
    ├── phase3_semantic_view/               # Semantic View for Cortex Analyst
    ├── phase4_stored_proc/                 # Refund stored procedure
    ├── phase5_agent/                       # Agent creation
    ├── phase6_streamlit/                   # Streamlit app + environment.yml
    │   ├── streamlit_app.py
    │   ├── environment.yml
    │   └── 01_deploy_streamlit.sql
    ├── phase7_test/                        # Verification queries
    ├── phase8_guardrails/                  # RBAC, model RBAC, budget, hardened agent
    └── cleanup/                            # Teardown script
```

## Snowflake Objects Created

| Object | Type | Fully Qualified Name |
|--------|------|----------------------|
| Database | DATABASE | `RETAILBOT_DB` |
| Schema | SCHEMA | `RETAILBOT_DB.SUPPORT` |
| Search Service | CORTEX SEARCH SERVICE | `RETAILBOT_DB.SUPPORT.PRODUCT_SEARCH_SERVICE` |
| Semantic View | SEMANTIC VIEW | `RETAILBOT_DB.SUPPORT.ORDER_TRACKING_VIEW` |
| Refund Procedure | PROCEDURE | `RETAILBOT_DB.SUPPORT.REQUEST_REFUND` |
| Verify Procedure | PROCEDURE | `RETAILBOT_DB.SUPPORT.VERIFY_CUSTOMER` |
| Agent | AGENT | `RETAILBOT_DB.SUPPORT.RETAILBOT` |
| Streamlit App | STREAMLIT | `RETAILBOT_DB.SUPPORT.RETAILBOT_CHAT` |
| Budget | BUDGET | `RETAILBOT_DB.BUDGETS.RETAILBOT_BUDGET` |
| User Role | ROLE | `RETAILBOT_USER_ROLE` |
| Admin Role | ROLE | `RETAILBOT_ADMIN_ROLE` |
| Cost Tag | TAG | `RETAILBOT_DB.SUPPORT.COST_CENTER` |

## Demo Scenarios

See [DEMO_SCRIPT.md](DEMO_SCRIPT.md) for a full walkthrough, but here's the quick version:

1. **Product Q&A** — "What are the top-rated wireless headphones you carry?"
2. **Product Support** — "How do I pair the ProSound Elite speaker with Bluetooth?"
3. **Order Lookup** (triggers verification) — "Can you check the status of order 1011?" (use `sarah.j@email.com` / `512-555-0101`)
4. **All Orders** — "Show me all orders for this account"
5. **Refund Request** — "I want a refund for order 1001 — the product arrived defective"
6. **Failed Verification** — New conversation, ask for order status with wrong credentials

## Cleanup

Run `scripts/cleanup/cleanup.sql` to drop all objects.

## Learn More

Detailed video tutorial coming soon on [Cloud and Coffee with Navnit](https://www.youtube.com/@CloudAndCoffeeWithNavnit).
