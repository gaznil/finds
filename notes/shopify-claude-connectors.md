# Connect Claude to a Shopify store: official connector vs your own JSON connector

Checked 7 Dec 2026 (Shopify help page: help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools/shopify-connector-for-claude).

## Which one?
- **Official Shopify connector**: start here. Free, a few clicks, no code, can do almost everything.
- **Your own JSON connector** (a small local server you add to Claude's config file): only when you want
  fixed, safe tools for one repeated job (SEO batches, blog drafts) with your own backups and limits.

## 1. Official Shopify connector (recommended)

**What it can do**
- Products, collections, prices, descriptions, inventory, orders, customers, discounts, analytics.
- Any Admin API change through `graphql_mutation`, so pages, menus, blogs and more are reachable.
- Theme edits: saved to an **unpublished copy** of your theme (`theme_commit`), preview with
  `theme_screenshot`, go live with `theme_publish` only after you confirm. So a full redesign is safe to try.
- Upload images/files; can even build a store before you have a Shopify account.

**Limits**
- Edits need you to approve edit access in Shopify (start view-only if unsure).
- Not for refunds or order edits. Checkout redesign still needs Shopify Plus.
- Shopify admin stays the main place for payments, shipping, domains and apps.

**Setup (2 min)**
1. Open claude.ai in a desktop browser.
2. Settings (or Customize) > Connectors > find **Shopify** > Connect.
3. Sign in to your store and approve the access it asks for.
4. In a chat, mention "Shopify" and check the connector is switched on for that chat.

## 2. Your own JSON connector (Claude Desktop / Claude Code)

**What it is**: a small Python server on your PC that talks to the Shopify Admin API with a store token.
You choose exactly which tools exist (for example: edit SEO fields, edit theme files with an automatic
backup first, create blog drafts). Nothing else is possible, which is the point.

**Setup**
1. Shopify admin > Settings > Apps > Develop apps (or the Dev Dashboard) > create an app.
2. Give it only the scopes you need (e.g. `read_products, write_products, read_content, write_content,
   read_themes, write_themes`) > install > copy the Admin API token (starts with `shp...`).
3. Save the token in a text file on your PC. Never paste it into the config or a chat.
4. Add the server to Claude's config file (`%APPDATA%\Claude\claude_desktop_config.json`, or
   `claude mcp add` for Claude Code):

```json
{
  "mcpServers": {
    "my-shopify": {
      "command": "C:\\path\\to\\python.exe",
      "args": ["C:\\path\\to\\shopify-mcp\\server.py"],
      "env": {
        "SHOPIFY_SHOP": "your-store.myshopify.com",
        "SHOPIFY_CREDS_FILE": "C:\\path\\to\\token.txt",
        "SHOPIFY_MCP_NAME": "my-shopify"
      }
    }
  }
}
```
5. Fully quit and reopen Claude. Ask: "check my Shopify connection".

**Limits**: only the tools you wrote. If a tool is missing (create page, duplicate theme, menus) you add it;
Shopify's API allows those. A theme-file tool writes to whatever theme id you give it, so point it at a copy.

## Never fixable by any connector
Checkout design (non-Plus), custom response headers.
