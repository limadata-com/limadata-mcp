# Limadata MCP Server

Connect Limadata directly to Claude and other AI agents via the [Model Context Protocol](https://modelcontextprotocol.io).

The Limadata MCP server exposes every Limadata tool to your AI agent. Ask Claude to enrich a contact, find a work email, look up a company, or research a prospect — it uses Limadata under the hood and bills your credits automatically.

**Server URL:** `https://app.limadata.com/mcp`

---

## Installation

### Claude.ai, Desktop App, Cowork & Scheduled Tasks

Add Limadata as a Custom Connector. Authentication is 1-click OAuth — no API key needed.

1. Go to **Settings → Connectors**
2. Click **Add custom connector**
3. Enter the URL: `https://app.limadata.com/mcp`
4. Authorize

The connector syncs across web, desktop, and scheduled tasks.

### Claude Code & CLI

Run once in your terminal to register the server globally across all CLI projects:

```bash
claude mcp add limadata https://app.limadata.com/mcp \
  --transport http \
  --header "x-api-key: YOUR_API_KEY"
```

Find your API key in your [Limadata dashboard](https://app.limadata.com). Treat it like a password — don't commit it to source control.

### Other MCP clients

Any client supporting HTTP transport works. Example config:

```json
{
  "mcpServers": {
    "limadata": {
      "type": "http",
      "url": "https://app.limadata.com/mcp",
      "headers": {
        "x-api-key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## Available Tools

All tools become available automatically once the server is connected. **Credits are charged only on success** unless otherwise noted.

### Research & Web

| Tool | Cost | Description |
|---|---|---|
| `web_search` | 0.1 credits | Google web search returning titles, URLs, and snippets |
| `web_extract` | 0.1 / URL | Extracts clean markdown from any web page. Accepts 1–10 URLs per call |

### Enrichment

| Tool | Cost | Description |
|---|---|---|
| `enrich_person` | 1–5 credits | Full professional profile from a LinkedIn URL or email — work history, education, skills, current company |
| `enrich_company` | 1 credit | Firmographic data from a domain or LinkedIn URL — industry, headcount, funding, tech stack, and more |

### Contact Discovery

| Tool | Cost | Description |
|---|---|---|
| `find_work_email` | 1 credit | Work email from full name + company domain. Charged only when found |
| `find_work_email_from_linkedin` | 3 credits | Work email from a LinkedIn profile URL. Resolves current company automatically |
| `find_personal_email` | 5 credits | Personal email (Gmail, etc.) from LinkedIn, GitHub, X, or work email |
| `verify_email` | 0.3 credits | Verify deliverability using real-time SMTP and identity checks |
| `find_phone_number` | 10 credits | Phone numbers from a LinkedIn URL, or name + company. Charged only when found |
| `find_hashed_emails` | 1 credit | SHA-256 hashed emails for ad audience matching on Meta, Google, X, and Reddit |

### Identity

| Tool | Cost | Description |
|---|---|---|
| `identity_resolution` | 2 credits | Find LinkedIn, GitHub, X, and Facebook profiles from name + company or domain |
| `reverse_email_lookup` | 5 credits | Find social profiles from any email address — work or personal |

### Social & Jobs

| Tool | Cost | Description |
|---|---|---|
| `get_posts` | 0.5 credits | Retrieve posts from a profile with pagination. Charged by number of posts returned |
| `get_post_reactions` | 0.3 credits | List people who reacted to a post. Supports pagination and result limits |
| `get_post_comments` | 0.3 credits | Comments on a post with pagination. Each comment returned costs credits |
| `search_posts` | 2 credits | Search posts by keyword, sorted by relevance or recency |
| `search_jobs` | 2 credits | Find job postings by keywords and location with pagination |
| `get_company_jobs` | 2 credits | Job listings from a company profile. 20 results per page |

### Database

| Tool | Cost | Description |
|---|---|---|
| `db_search_companies` | 0.1 / record | Search companies using filter expressions |
| `db_search_people` | 0.1 / record | Search people using filter expressions |
| `db_autocomplete` | Free | Autocomplete values for database enum fields |

### Account

| Tool | Cost | Description |
|---|---|---|
| `get_credits_balance` | Free | Current credit balance. Agents call this automatically before expensive lookups |

---

## Example Usage

Once connected, just talk to your agent in plain language.

**Prospect research**
> "I'm meeting Sarah Johnson from Stripe tomorrow. Can you pull up her profile and find her work email?"

Searches for Sarah Johnson at Stripe, enriches her profile, then finds her work email — all in one conversation.

**Company intelligence**
> "Give me an overview of Notion — size, funding, tech stack, and who their VP of Engineering is."

Enriches `notion.so`, finds the VP of Engineering via web search, then enriches that person's profile.

**Bulk list enrichment**
> "Here are 10 LinkedIn URLs from our CRM. Enrich each one and give me a table with name, title, company, and email."

Calls `enrich_person` for each URL in parallel, then formats a clean summary table.

**Outbound contact finding**
> "Find the Head of Sales at Figma and get me their work email and phone number."

Searches the web for the role, enriches the person, then runs `find_work_email` and `find_phone_number`.

---

## Credits & Billing

Credits are drawn from your Limadata account balance and charged per successful call. Tools marked *"charged only when found"* cost nothing on a miss. Check your balance any time by asking your agent, or via `get_credits_balance`.

---

## Security

- Your API key grants full access to your Limadata account and credits. Never commit it to a repository or share it publicly.
- Prefer OAuth (Custom Connector) where available — it avoids handling raw keys entirely.
- Rotate your key from the dashboard if you suspect it has been exposed.

---

## Support

- Documentation: https://app.limadata.com
- Issues: open one in this repository
