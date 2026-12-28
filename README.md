# NeurLead AI CRM — MCP server

<img src="assets/logo-512.png" alt="NeurLead" width="96">

Run your home-service CRM from your AI assistant: see who is waiting for a reply, draft replies and estimates from your own price list, check the schedule and unpaid invoices.

**Remote MCP endpoint (streamable HTTP, OAuth 2.0 with PKCE and dynamic client registration):** `https://mcp.neurlead.com/connect/mcp`

NeurLead is a CRM and AI dispatcher for home-service companies: handyman, cleaning, windows and glass, roofing, plumbing, painting and similar trades. Connect your own NeurLead workspace and your assistant works with your real data: leads and their chats, calls, your price list, schedule, technicians, estimates and invoices.

## What you can ask
- "Who is waiting for a reply, and what should I answer?"
- "Which invoices have been unpaid for more than three days?"
- "Which technicians are free Friday morning?"
- "Set up my CRM from our website and ask me only what is missing."

## You stay in control
- You sign in to your own workspace as its owner; the AI reaches that workspace only.
- For each area you choose whether the AI has no access, can look, or can change.
- A new connection has full access unless you change it: an ordinary text to a customer goes out as soon as you say yes in your AI chat. Switch to "suggest only" mode if you want drafts that a person sends.
- Recording an outside payment, voiding invoices or estimates, booking visits, starting a campaign, and changing prices or setup after go-live always wait for a person.
- Sensitive topics (refunds, cancellations, complaints, damage, contracts, card numbers) always go to a person.
- Every request is written to an audit log in your workspace; you can disconnect the AI at any moment.

## Connect
Claude: Settings → Connectors → Add custom connector → `https://mcp.neurlead.com/connect/mcp`

ChatGPT: add a custom MCP server with the same address.

Claude Code (plugin):

```
/plugin marketplace add Neurlead/neurlead-crm-mcp
/plugin install neurlead-crm@neurlead-crm
```

Gemini CLI (extension):

```
gemini extensions install https://github.com/Neurlead/neurlead-crm-mcp
```

Any MCP client:

```json
{ "mcpServers": { "neurlead-crm": { "type": "http", "url": "https://mcp.neurlead.com/connect/mcp" } } }
```

You need a NeurLead workspace: https://neurlead.com/signup

## Tools
100 tools. Each one needs the right shown next to it; you grant rights per area when you connect, and can change them later. "asks first" means the action waits for a person's confirmation.

| Tool | What it does | Right | Kind |
|---|---|---|---|
| `create_lead` | Create a lead | `leads:create` | write |
| `list_leads` | List leads with rich filters | `leads:read` | read |
| `get_lead` | Get a lead with its chat and notes | `leads:read` | read |
| `send_message` | Send a message to the customer | `chat:write` | write (asks first) |
| `add_note` | Add an internal note | `notes:write` | write |
| `register_webhook` | Register a webhook endpoint | `webhooks:manage` | write |
| `list_webhooks` | List my webhook endpoints | `webhooks:manage` | read |
| `search` | Search the CRM | `leads:read` | read |
| `fetch` | Fetch a lead by id | `leads:read` | read |
| `list_technicians` | List technicians | `catalog:read` | read |
| `get_price_list` | Price list | `catalog:read` | read |
| `get_dictionaries` | Dictionaries | `catalog:read` | read |
| `list_calls` | Calls of a lead | `calls:read` | read |
| `list_neuro_sessions` | AI assistant conversations | `calls:read` | read |
| `get_neuro_session` | AI assistant conversation | `calls:read` | read |
| `get_call` | Call details | `calls:read` | read |
| `get_reports_summary` | Reports summary | `reports:read` | read |
| `get_audit_log` | Who changed what | `leads:read` | read |
| `create_task` | Create a task for a person | `tasks:write` | write (asks first) |
| `list_tasks` | Open tasks | `tasks:write` | read |
| `update_lead` | Update lead fields | `leads:write` | write (asks first) |
| `list_estimates` | Estimates of a lead | `money:read` | read |
| `list_invoices` | Invoices of a lead | `money:read` | read |
| `get_estimate` | Estimate details | `money:read` | read |
| `get_invoice` | Invoice details | `money:read` | read |
| `draft_estimate` | Draft an estimate | `estimates:draft` | write |
| `draft_invoice` | Draft an invoice | `invoices:draft` | write |
| `send_invoice` | Send an invoice | `invoices:send` | write (asks first) |
| `mark_invoice_paid` | Record a payment | `invoices:mark_paid` | write (asks first) |
| `void_invoice` | Void an invoice | `invoices:void` | write (asks first) |
| `void_estimate` | Void an estimate | `estimates:send` | write (asks first) |
| `save_business_rule` | Save a business rule / playbook policy | `setup:write` | write (asks first) |
| `send_estimate` | Send an estimate | `estimates:send` | write (asks first) |
| `call_customer` | Call the customer | `calls:create` | write (asks first) |
| `add_price` | Add a price-list item | `prices:write` | write (asks first) |
| `update_price` | Change a price-list item | `prices:write` | write (asks first) |
| `list_campaigns` | List campaigns | `campaigns:write` | read |
| `get_campaign` | Campaign details | `campaigns:write` | read |
| `create_campaign` | Draft an SMS campaign | `campaigns:write` | write |
| `start_campaign` | Start a campaign | `campaigns:write` | write (asks first) |
| `list_companies` | Find companies | `companies:read` | read |
| `get_company` | Company with its leads | `companies:read` | read |
| `create_company` | Create a company | `companies:write` | write |
| `update_company` | Update a company | `companies:write` | write (asks first) |
| `link_lead_company` | Link a lead to a company | `companies:write` | write |
| `set_status` | Change lead status | `status:write` | write (asks first) |
| `block_number` | Block the customer's number | `leads:write` | write (asks first) |
| `unblock_number` | Unblock the customer's number | `leads:write` | write (asks first) |
| `close_lead` | Close a lead with a reason | `status:write` | write (asks first) |
| `get_thread` | Conversation of a lead | `leads:read` | read |
| `update_task` | Close, reassign or move a task | `tasks:write` | write (asks first) |
| `get_payments` | Payments of a lead | `money:read` | read |
| `find_estimates` | Find estimates across all cards | `money:read` | read |
| `find_invoices` | Find invoices across all cards | `money:read` | read |
| `find_payments` | Recent payments across all cards | `money:read` | read |
| `update_estimate` | Edit a draft estimate | `estimates:draft` | write (asks first) |
| `update_invoice` | Edit a draft invoice | `invoices:draft` | write (asks first) |
| `attach_estimate_photo` | Put a picture on an estimate | `estimates:draft` | write |
| `export_conversation_pdf` | Export a conversation as PDF | `files:write` | write |
| `get_schedule` | Technician schedule | `schedule:read` | read |
| `book_visit` | Book a visit | `visits:write` | write (asks first) |
| `get_changes` | What changed since | `leads:read` | read |
| `get_dispatch_radar` | What is burning right now | `schedule:read` | read |
| `recommend_technician` | Who should go to this lead | `schedule:read` | read |
| `get_waiting` | Who is waiting | `leads:read` | read |
| `lookup` | Find a person | `leads:read` | read |
| `list_files` | Files of a lead | `leads:read` | read |
| `get_file_content` | Download file content | `leads:read` | read |
| `get_lead_dossier` | All-in-one lead dossier | `leads:read` | read |
| `broadcast_tech_offer` | Send Uber-style tech offer | `leads:write` | write |
| `message_technician` | Message a technician | `leads:write` | write |
| `assign_technician` | Assign technician to lead | `leads:write` | write (asks first) |
| `attach_file` | Attach a file to a lead | `files:write` | write |
| `get_setup` | Setup status — START HERE to configure a workspace | `setup:write` | read |
| `parse_website` | Read the company website into the profile | `setup:write` | write |
| `update_profile` | Save company profile settings | `setup:write` | write (asks first) |
| `set_prices` | Set the price list | `setup:write` | write (asks first) |
| `set_schedule` | Set working hours | `setup:write` | write (asks first) |
| `add_technician` | Add a technician (installer, crew, field worker) | `setup:write,team:write` | write |
| `add_staff` | Add a dispatcher login | `setup:write,team:write` | write (asks first) |
| `get_blocks` | The workspace as blocks — what is on, what is not, who can switch it on | `setup:write` | read |
| `get_phone_setup` | Twilio phone status, balance, and available numbers | `setup:write` | read |
| `buy_phone_number` | Buy a Twilio business phone number | `setup:write` | write (asks first) |
| `submit_a2p_registration` | Submit A2P 10DLC texting registration | `setup:write` | write |
| `get_crm_migration_playbooks` | Get CRM migration guides (Housecall Pro, Jobber, Workiz, GoHighLevel, ServiceTitan) | `setup:write` | read |
| `run_crm_api_extract` | Extract data directly from old CRM via API | `setup:write` | write |
| `import_crm_batch` | Batch import records from another CRM (JSON or CSV converted) | `setup:write` | write (asks first) |
| `complete_setup` | Mark the workspace live | `setup:write` | write (asks first) |
| `get_team` | The team | `team:read` | read |
| `get_team_locations` | Where the technicians are | `team:read` | read |
| `get_timesheets` | Timesheets | `team:read` | read |
| `get_payroll` | Payroll totals | `team:read` | read |
| `update_technician` | Update a technician | `team:write` | write (asks first) |
| `set_technician_areas` | Set a technician's service areas | `team:write` | write (asks first) |
| `update_staff` | Update a staff login | `team:write` | write (asks first) |
| `list_waiting_cards` | My cards waiting for a yes | `null` | read |
| `confirm_action` | Confirm a waiting card (after the person said yes in the chat) | `null` | write (asks first) |
| `reject_action` | Drop a waiting card | `null` | write (asks first) |
| `send_feedback` | Tell the NeurLead team what to improve | `null` | write |
| `list_my_feedback` | What happened to the feedback sent from this workspace | `null` | read |

The live list with full schemas: https://neurlead.com/connect/docs

## Links
- Product: https://neurlead.com/connect
- Documentation: https://neurlead.com/connect/docs
- Privacy: https://neurlead.com/connect/privacy
- Terms: https://neurlead.com/connect/terms
- Official MCP Registry: `com.neurlead/crm`
- Contact: hello@neurlead.com
