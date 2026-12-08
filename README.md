# dealcode Plugin for Claude

The **dealcode** plugin pairs the remote dealcode MCP App connector (`https://app.dealcode.ai/mcp/claude`) with workflow skills so Claude works across your dealcode AI Workspace (sales, marketing, recruiting, delivery, and operations on one shared database hosted in Germany), covering shared CRM records, tasks, meetings, campaigns, sequences, funnels, newsletters, social calendars, and your unified inbox.

## What Is Included

- **Remote MCP Connector:** Connects over HTTPS Streamable HTTP to `https://app.dealcode.ai/mcp/claude` using OAuth 2.1 with PKCE (`S256`). Each user signs in with their own dealcode AI Workspace credentials and approves scoped permissions on the consent screen.
- **Interactive MCP App Views:** Displays interactive workspace analytics dashboards, filterable account and pipeline explorers, campaign message previews, and social editorial calendars directly inside Claude.
- **Workflow Skill (`dealcode-workflows`):** Teaches Claude to inspect workspace context before writing, ask concise clarifying questions when business choices are open, confirm category names before imports, and preview campaigns and funnels before publishing or activating them.

## B2B Contact Data Sources, Legal Basis & Opt-Out (GDPR)

- **Data Sources:** B2B contact searches and enrichment queries run on demand at the workspace customer's instruction against publicly accessible business sources (corporate websites, press releases, official business registries, publicly indexed professional profiles) and vetted B2B verification gateways. Dealcode does not act as a consumer address broker or sell static personal lists.
- **Legal Basis:** Processing is restricted strictly to business-to-business (B2B) relationships under GDPR Art. 6(1)(f) (legitimate business interest), Art. 6(1)(b) (contract performance), or Art. 6(1)(a) (consent). Dealcode GmbH operates as a data processor for its customers under a Data Processing Agreement (Art. 28 GDPR).
- **Opt-Out & Immediate Removal (Art. 17 & Art. 21 GDPR):** Any listed person can object to processing and block future search, enrichment, and campaign delivery immediately via the online form at https://www.dealcode.ai/en/opt-out or by emailing privacy@dealcode.ai. Opted-out addresses are stored as one-way SHA-256 hashes on the platform-wide Do-Not-Search and Do-Not-Contact suppression list.

## Campaign Unsubscribe & Opt-Out Enforcement

- **Mandatory Unsubscribe Links:** Every email sequence includes a one-click unsubscribe link in the footer that immediately adds the recipient to the customer workspace exclusion list and prevents further sequence messages.
- **Technical Suppression Gates:** Workspace exclusion lists (`list_categories_and_exclusions`, `manage_categories_and_exclusions`) and the platform-wide opt-out list are enforced before lead imports and before campaign dispatch.
- **Auto-Stop & Preview Approval:** Sequences pause automatically when a recipient replies, unsubscribes, or objects, and write tools require message previews plus single-use approval tokens before activation.

## Requirements & Privacy

- Requires an active dealcode AI Workspace (Trial or Enterprise) and a Workspace Owner or Administrator account to authorise the OAuth connection.
- No credentials or API keys are stored in this plugin. All authentication is handled via OAuth 2.1 tokens issued for the user's selected workspace.
- Privacy Policy: https://www.dealcode.ai/en/legal/privacy-policy
- B2B Opt-Out & Removal Form: https://www.dealcode.ai/en/opt-out
- Privacy Contact: privacy@dealcode.ai
- Support: support@dealcode.ai
