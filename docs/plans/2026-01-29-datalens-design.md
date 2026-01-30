# DataLens - Design Document

*Date: 2026-01-29*
*Status: Draft*

## Overview

DataLens is a web app that lets anyone create data visualizations from official government and institutional sources to support factual claims and fact-check political statements.

### Problem

Political debates often devolve into "my source vs your source" or rely on anecdotes. Official data exists but is buried in clunky government portals, requires technical skill to extract, and is hard to visualize.

### Solution

DataLens makes official data accessible and visual for regular people. Unlike generic chart tools, DataLens is purpose-built for official data - sources are pre-integrated, cited automatically, and methodology is transparent.

### Target Users

**Phase 1:** General public - people who want to back up an argument, fact-check a claim, or explore data out of curiosity. No data science skills required.

**Future:** Journalists, fact-checkers, policy advocates, activists.

### Business Model

Freemium with Stripe subscriptions.

---

## User Flows

### Flow 1: Quick Graph (No Account)

1. User lands on homepage, sees featured datasets (e.g., "US Crime Rates", "EU Immigration Stats")
2. Clicks a dataset → sees a simple graph builder
3. Selects variables (e.g., "violent crime per capita", "by year", "US vs Germany")
4. Graph renders instantly with source citation
5. Can download as image (watermarked) or create account to save/share

### Flow 2: Registered User

1. Signs up via email or Google OAuth
2. Creates graphs, saves them to personal dashboard
3. Gets shareable public links for each graph
4. Can duplicate and modify existing graphs
5. Free tier: watermarked exports, basic chart types

### Flow 3: Paid User

1. Upgrades via Stripe checkout
2. Unlocks: no watermark, embed codes, high-res/SVG export, advanced chart types, API access
3. Can create team workspace (invite collaborators)

### Flow 4: Viewer (Shared Link)

1. Someone clicks a DataLens link shared on social media
2. Sees interactive graph with full source citations
3. Can click "Explore this data" to modify or create their own version
4. Prompted to sign up if they want to save

---

## Technical Architecture

### Frontend (Next.js)

- **Pages:** Landing, Graph Builder, Dashboard, Public Graph View, Pricing, Auth
- **Charting:** Recharts or Chart.js
- **State:** React Query for data fetching, Zustand or Context for UI state
- **Styling:** Plain CSS

### Backend (Node.js + Next.js API Routes)

- API routes handle: auth, graph CRUD, data fetching from official sources, Stripe webhooks
- Can split into separate Node service later for heavier processing

### Database (PostgreSQL)

- **Tables:** Users, Graphs, Datasets (cached), Subscriptions, Teams
- **ORM:** Prisma

### External Services

| Service | Provider |
|---------|----------|
| Auth | NextAuth.js (email/password + OAuth) |
| Payments | Stripe |
| Hosting | Vercel or Railway/Render |
| Data | Census, FBI, BLS, Eurostat, World Bank, etc. |

### Data Caching Layer

- Official APIs can be slow/rate-limited
- Cache fetched data in PostgreSQL with refresh schedules (daily/weekly)
- Normalized schema so different sources can be queried uniformly

---

## Data Sources

### Phase 1 - US

| Source | Data Types |
|--------|------------|
| Census Bureau API | Demographics, population, income |
| FBI Crime Data API (UCR) | Violent crime, property crime, by region |
| Bureau of Labor Statistics | Employment, unemployment, wages |
| CDC WONDER | Health statistics, mortality |

### Phase 1 - International

| Source | Data Types |
|--------|------------|
| Eurostat | EU demographics, immigration, crime, economy |
| World Bank Open Data | Global indicators (GDP, population, poverty) |
| UN Data | International statistics |
| OECD Stats | Developed country comparisons |

### Data Integration Approach

1. Build an adapter for each source (handles their specific API format)
2. Normalize into common schema: `{ metric, value, date, region, source_url }`
3. Cache in PostgreSQL with metadata (last updated, refresh schedule)
4. Expose via internal API that the graph builder queries

### Curated Datasets

Pre-built, human-labeled collections for beginners:
- "Violent Crime by Country (2010-2023)"
- "EU Immigration Statistics"
- "US Employment Trends"

Users pick from a menu rather than navigating raw APIs.

---

## Graph Builder Features

### Chart Types (MVP)

- Bar chart (single + grouped)
- Line chart (single + multi-line)
- Area chart
- Horizontal bar (rankings)

### Builder Interface

1. **Select dataset** - Browse curated datasets or search
2. **Choose metrics** - What to measure (e.g., "violent crime rate per 100k")
3. **Choose dimensions** - How to break it down (by country, by year, etc.)
4. **Filter** - Narrow to specific countries, date ranges
5. **Compare** - Add multiple regions/groups to the same chart
6. **Customize** - Colors, title, axis labels, legend position

### Automatic Citation

- Every graph displays source attribution (e.g., "Source: FBI UCR 2023")
- Clicking the citation links to the original data
- Methodology notes where relevant

### Output Options

- Interactive preview (hover for values)
- PNG export (watermarked on free tier)
- SVG/PDF export (paid tier)
- Embed code (paid tier)
- Public shareable link

---

## Pricing Tiers

### Free Tier

- Access to all curated datasets
- Basic chart types (bar, line, area)
- Save up to 10 graphs
- Shareable public links
- PNG export with watermark
- Standard resolution

### Paid Tier (~$10-15/month)

- Everything in Free, plus:
- Unlimited saved graphs
- No watermark
- High-res PNG + SVG + PDF export
- Embed codes
- Advanced chart types (stacked bar, multi-axis, trend lines)
- API access
- Priority data refresh
- Raw data source access

### Team Tier (Future, ~$25-40/month)

- Everything in Paid, plus:
- Multiple seats
- Shared team workspace
- Custom branding
- Usage analytics

---

## Implementation Phases

### Phase 1 - MVP (Core Loop)

- Landing page
- Auth (email/password + Google OAuth)
- 5-10 curated datasets
- Graph builder (bar + line charts)
- Save graphs to dashboard
- Public shareable links
- PNG export with watermark
- User settings page

### Phase 2 - Monetization

- Stripe integration
- Paid tier unlocks
- Pricing page
- Billing management

### Phase 3 - Growth Features

- More datasets + data sources
- Advanced chart types
- Raw data source access
- API access
- Social preview cards

### Phase 4 - Teams & Scale

- Team workspaces
- Custom branding
- Analytics
- Additional OAuth providers

### Out of Scope (For Now)

- Maps/geographic visualization
- Mobile app
- Real-time data dashboards

---

## Open Questions

- Final product name (DataLens is working title)
- Exact pricing points ($10 vs $12 vs $15/month)
- Which OAuth providers beyond Google (GitHub? Twitter?)
- Hosting choice (Vercel vs Railway vs Render)
