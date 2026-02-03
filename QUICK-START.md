# Quick Start: n8n MCP with Mistral Vibe CLI

## 30-Second Setup

1. **Install Mistral Vibe:**
   ```bash
   pip install mistral-vibe
   ```

2. **The configuration is already set up** in `.vibe/config.toml`

3. **Start using it:**
   ```bash
   cd /home/user/easy-build-websites
   vibe
   ```

4. **Try your first query:**
   ```
   vibe> What n8n nodes are available for Slack?
   ```

That's it! 🎉

## What You Can Do

### 1. Discover n8n Nodes
```
What n8n nodes can integrate with Google Sheets?
Show me all database nodes in n8n
List AI-related nodes available in n8n
```

### 2. Get Documentation
```
How do I configure the Gmail node?
What parameters does the HTTP Request node have?
Show me examples of the Slack node
```

### 3. Find Templates
```
Find n8n templates for email automation
Show me workflows for data synchronization
What are popular customer onboarding workflows?
```

### 4. Build Workflows
```
Create a workflow that sends Slack notifications for new GitHub issues
Build a workflow to sync Airtable data to PostgreSQL
Design an automated social media posting workflow
```

### 5. Manage Workflows (if API configured)
```
List my n8n workflows
Show workflow details for ID 123
Create this workflow in my n8n instance
```

## Configure n8n API (Optional)

To manage workflows directly in your n8n instance:

1. **Get your API key:**
   - Open n8n → Settings → API
   - Create new API key

2. **Add to `.vibe/config.toml`:**
   ```toml
   [mcp_servers.env]
   N8N_API_URL = "http://localhost:5678"
   N8N_API_KEY = "your-api-key-here"
   ```

3. **Restart Vibe and you're ready!**

## Example Workflow Creation

```
vibe> I need a workflow that:
      1. Triggers when a new row is added to Google Sheets
      2. Enriches the data with an API call
      3. Sends a formatted message to Discord

AI will:
✅ Search for relevant n8n nodes
✅ Show you configuration examples
✅ Build the complete workflow
✅ (Optional) Create it directly in your n8n instance
```

## Safety Reminder

⚠️ **Always test in a development environment first!**
- Don't edit production workflows with AI
- Make backups before changes
- Review all AI-generated configurations

## Need More Details?

See `n8n-mcp-mistral-setup.md` for comprehensive documentation.

## Troubleshooting

**Vibe doesn't see n8n tools?**
```bash
# Check config location
ls .vibe/config.toml

# Restart with debug logging
vibe --log-level debug
```

**Can't install npx?**
```bash
# Install Node.js first
node --version  # Should be v18+
```

**Want to use Docker instead?**
```bash
docker pull ghcr.io/czlonkowski/n8n-mcp:latest
```
Then update `.vibe/config.toml` (see full guide).

---

Ready to automate everything with AI? Start Vibe and ask away! 🚀
