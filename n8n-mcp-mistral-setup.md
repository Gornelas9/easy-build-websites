# n8n MCP Server Setup for Mistral Vibe CLI

This guide will help you configure the n8n MCP server to work with Mistral Vibe CLI, enabling AI-powered workflow management in n8n.

## What is n8n-MCP?

n8n-MCP is a Model Context Protocol server that provides AI assistants with access to:
- **1,084+ n8n nodes** (537 core + 547 community nodes)
- **87% documentation coverage** from official n8n docs
- **2,646 real-world workflow examples**
- **2,709 workflow templates** with metadata
- **265 AI-capable tool variants**

## Prerequisites

1. **Mistral Vibe CLI** installed
   ```bash
   pip install mistral-vibe
   ```

2. **Node.js** (for running n8n-mcp via npx)
   ```bash
   node --version  # Should be v18 or higher
   ```

3. **(Optional) n8n instance** for direct workflow management
   - Local: http://localhost:5678
   - Cloud: Your n8n cloud URL

## Installation Options

### Option 1: NPX (Recommended for Mistral Vibe)

The configuration in `.vibe/config.toml` uses this method:

```toml
[[mcp_servers]]
name = "n8n"
transport = "stdio"
command = "npx"
args = ["n8n-mcp"]
```

**No installation needed!** npx will automatically download and run n8n-mcp.

### Option 2: Docker

If you prefer Docker:

```bash
docker pull ghcr.io/czlonkowski/n8n-mcp:latest
```

Then update your config:

```toml
[[mcp_servers]]
name = "n8n"
transport = "stdio"
command = "docker"
args = ["run", "--rm", "-i", "ghcr.io/czlonkowski/n8n-mcp:latest"]
```

### Option 3: Hosted Service

For quick testing (100 free calls/day):

```toml
[[mcp_servers]]
name = "n8n_hosted"
transport = "http"
url = "https://dashboard.n8n-mcp.com"
# Note: Check dashboard.n8n-mcp.com for actual API endpoint and authentication
```

## Configuration

### Step 1: Set Up Configuration Directory

Mistral Vibe looks for configuration in two locations (in order):
1. `./.vibe/config.toml` (project-specific)
2. `~/.vibe/config.toml` (global)

For this project, the configuration is already created at:
```
/home/user/easy-build-websites/.vibe/config.toml
```

### Step 2: Configure n8n API Access (Optional)

To manage workflows directly in your n8n instance, add your API credentials:

```toml
[mcp_servers.env]
N8N_API_URL = "http://localhost:5678"
N8N_API_KEY = "your-api-key-here"
```

**Getting your n8n API Key:**
1. Open your n8n instance
2. Go to Settings → API
3. Create a new API key
4. Copy and paste it into the config

**For Docker-based n8n:**
```toml
N8N_API_URL = "http://host.docker.internal:5678"
```

### Step 3: Test the Configuration

Run Mistral Vibe in your project directory:

```bash
cd /home/user/easy-build-websites
vibe
```

You should see n8n tools available. Try:

```
vibe> What n8n nodes are available for sending emails?
```

Or:

```
vibe> Show me n8n workflow templates for data processing
```

## Using n8n-MCP with Mistral Vibe

### Available Capabilities

With n8n-MCP, you can:

1. **Discover Nodes**
   - "What n8n nodes can I use for Slack integration?"
   - "Show me all AI-related n8n nodes"
   - "List n8n nodes for database operations"

2. **Get Node Documentation**
   - "How do I configure the Gmail node in n8n?"
   - "What are the parameters for the HTTP Request node?"
   - "Show me examples of using the OpenAI node"

3. **Find Workflow Templates**
   - "Find n8n templates for email automation"
   - "Show me customer onboarding workflows in n8n"
   - "What are popular n8n templates for data synchronization?"

4. **Build Workflows**
   - "Create an n8n workflow that sends a Slack message when a new email arrives"
   - "Help me build a workflow to process CSV files and store data in PostgreSQL"
   - "Design a workflow for automated social media posting"

5. **Manage Workflows** (if API configured)
   - "List my n8n workflows"
   - "Show me the details of workflow ID 123"
   - "Create a new workflow in my n8n instance"
   - "Update the webhook URL in my notification workflow"

### Example Conversation

```
vibe> I need to create an n8n workflow that monitors a Google Sheet for new rows
      and sends a notification to Discord

AI: I'll help you create that workflow. Let me search for the relevant n8n nodes
    and show you how to configure them...

[AI uses n8n-mcp to find Google Sheets trigger node, Discord node, and provides
 a complete workflow configuration]

vibe> Can you show me a template for something similar?

AI: Let me search the n8n template library...

[AI finds relevant templates and extracts configuration examples]

vibe> Great! Now create this workflow in my n8n instance

AI: [If N8N_API_URL and N8N_API_KEY are configured, AI will create the workflow
     directly in your n8n instance]
```

## Tool Naming Convention

All n8n-mcp tools will be prefixed with `mcp_n8n_` in Mistral Vibe. For example:
- `mcp_n8n_search_nodes`
- `mcp_n8n_get_template`
- `mcp_n8n_list_workflows`

## Safety Best Practices

⚠️ **IMPORTANT SAFETY WARNINGS:**

1. **Never edit production workflows directly with AI**
   - Always make a copy first
   - Test in development environment
   - Export backups of important workflows
   - Validate changes before deploying

2. **Use separate n8n instances**
   - Development instance for AI experimentation
   - Production instance for live workflows
   - Configure `.vibe/config.toml` to point to dev instance

3. **Review all changes**
   - Don't blindly execute AI-generated workflows
   - Validate API credentials and permissions
   - Check for security vulnerabilities

## Advanced Configuration

### Environment Variables

You can set additional environment variables for n8n-mcp:

```toml
[mcp_servers.env]
LOG_LEVEL = "error"  # Reduces console output
DISABLE_CONSOLE_OUTPUT = "true"  # Prevents JSON parsing errors
N8N_MCP_TELEMETRY_DISABLED = "true"  # Disable telemetry
```

### Timeout Configuration

For large workflow operations:

```toml
[[mcp_servers]]
name = "n8n"
transport = "stdio"
command = "npx"
args = ["n8n-mcp"]
startup_timeout_sec = 30
tool_timeout_sec = 120
```

### Multiple n8n Instances

Configure multiple n8n instances (dev, staging, prod):

```toml
[[mcp_servers]]
name = "n8n_dev"
transport = "stdio"
command = "npx"
args = ["n8n-mcp"]
[mcp_servers.env]
N8N_API_URL = "http://localhost:5678"
N8N_API_KEY = "dev-api-key"

[[mcp_servers]]
name = "n8n_prod"
transport = "stdio"
command = "npx"
args = ["n8n-mcp"]
[mcp_servers.env]
N8N_API_URL = "https://n8n.yourcompany.com"
N8N_API_KEY = "prod-api-key"
```

Then use:
```
vibe> List workflows from n8n_dev
vibe> List workflows from n8n_prod
```

## Troubleshooting

### n8n-mcp not starting

1. **Check Node.js version:**
   ```bash
   node --version  # Should be v18+
   ```

2. **Test npx manually:**
   ```bash
   npx n8n-mcp
   ```

3. **Check logs:**
   ```bash
   vibe --log-level debug
   ```

### Can't connect to n8n API

1. **Verify n8n is running:**
   ```bash
   curl http://localhost:5678/healthz
   ```

2. **Test API key:**
   ```bash
   curl -H "X-N8N-API-KEY: your-key" http://localhost:5678/api/v1/workflows
   ```

3. **Check firewall/network settings**

### Tools not showing up

1. **Verify config location:**
   ```bash
   ls -la .vibe/config.toml
   ls -la ~/.vibe/config.toml
   ```

2. **Check TOML syntax:**
   - Ensure proper indentation
   - Check for unclosed quotes
   - Validate array syntax `[[mcp_servers]]`

3. **Restart Vibe:**
   ```bash
   vibe --reload-config
   ```

## Resources

- **n8n-MCP Repository:** https://github.com/czlonkowski/n8n-mcp
- **Mistral Vibe Documentation:** https://github.com/mistralai/mistral-vibe
- **n8n Documentation:** https://docs.n8n.io
- **MCP Protocol:** https://modelcontextprotocol.io

## Next Steps

1. **Start experimenting:**
   ```bash
   cd /home/user/easy-build-websites
   vibe
   ```

2. **Try example queries:**
   - "What can you help me with regarding n8n?"
   - "Show me available n8n integrations for Gmail"
   - "Find workflow templates for customer onboarding"

3. **Build your first AI-powered workflow:**
   - Describe what you want to automate
   - Let AI guide you through node selection
   - Review and test the generated workflow

Happy automating with n8n and Mistral Vibe! 🚀
