# Workflow Files for AI Agent Simulation

## Overview

This directory contains n8n workflow JSON files that can be imported directly into n8n for running the AI Agent simulation.

## Available Workflows

### 1. Quality Assurance Agent Workflow
**File:** `quality-agent-workflow.json`

**Purpose:** Automated visual inspection and defect detection using GPT-4 Vision

**Triggers:**
- Webhook: POST to `/webhook/quality-check`

**Key Nodes:**
- Webhook Trigger
- HTTP Request to OpenAI GPT-4 Vision
- Function: Parse AI Response
- Conditional Branch: Defect Severity
- Slack Alert (high severity)
- Airtable: Log Quality Data
- Webhook: Trigger Root Cause Analysis

**Required Credentials:**
- OpenAI API Key
- Slack Webhook URL
- Airtable API Key and Base ID

**Test Payload:**
```json
{
  "component_id": "ABC-12345",
  "image_url": "https://example.com/component-image.jpg",
  "production_line": "Line-3",
  "operator_id": "OP-447",
  "timestamp": "2025-11-29T10:30:00Z"
}
```

---

### 2. Predictive Maintenance Agent Workflow
**File:** `maintenance-agent-workflow.json`

**Purpose:** Monitor equipment health and predict failures using IoT sensor data

**Triggers:**
- Schedule: Every 5 minutes

**Key Nodes:**
- Schedule Trigger
- Google Sheets: Fetch Sensor Data
- Function: Calculate Health Score
- Conditional Branch: Risk Level
- Slack Alert (critical risk)
- Airtable: Create Work Order
- Airtable: Log Equipment Status
- Google Sheets: Update Dashboard

**Required Credentials:**
- Google Sheets API
- Slack Webhook URL
- Airtable API Key and Base ID

**Expected Sensor Data Format:**
```json
{
  "machine_id": "CNC-001",
  "temperature": 68.5,
  "vibration": 2.3,
  "pressure": 145.2,
  "power_consumption": 12.4,
  "operating_hours": 15240,
  "last_maintenance": "2025-10-15",
  "timestamp": "2025-11-29T10:35:00Z"
}
```

---

### 3. Production Optimization Agent Workflow
**File:** `production-agent-workflow.json`

**Purpose:** Dynamic scheduling and resource allocation using AI optimization

**Triggers:**
- Webhook: POST to `/webhook/new-order`

**Key Nodes:**
- Webhook Trigger
- Google Sheets: Check Inventory
- Airtable: Check Machine Availability
- HTTP Request: OpenAI GPT-4 Schedule Optimization
- Function: Parse & Validate Schedule
- Conditional Branch: Feasibility
- Airtable: Create Production Plan
- Slack Alert (if not feasible)
- Email: Notify Production Team

**Required Credentials:**
- OpenAI API Key
- Google Sheets API
- Airtable API Key
- Slack Webhook URL
- Email Service (Gmail/SendGrid)

**Test Payload:**
```json
{
  "order_id": "ORD-2025-1145",
  "customer_id": "CUST-8821",
  "product_type": "precision-gear",
  "quantity": 500,
  "customization": {
    "required": true,
    "specifications": "Custom bore diameter: 15.5mm"
  },
  "deadline": "2025-12-15",
  "priority": "high"
}
```

---

## Import Instructions

### n8n Cloud or Self-Hosted

1. **Open n8n Dashboard**
   - Navigate to your n8n instance
   - Click "Workflows" in the sidebar

2. **Import Workflow**
   - Click "Import from File" or use menu → Import
   - Select the JSON file from this directory
   - Click "Import"

3. **Configure Credentials**
   - Click on each node requiring credentials
   - Add your API keys and connection details:
     - OpenAI API Key: Get from https://platform.openai.com/api-keys
     - Airtable: Get from https://airtable.com/account
     - Slack: Create webhook at https://api.slack.com/messaging/webhooks
     - Google Sheets: Authorize via OAuth2

4. **Update Webhook URLs**
   - For Webhook nodes, note the generated URL
   - Update any inter-workflow webhooks to match

5. **Activate Workflow**
   - Toggle "Active" switch to enable
   - For scheduled workflows, they'll run automatically
   - For webhook workflows, they'll listen for requests

---

## Testing the Workflows

### Quality Agent Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/quality-check \
  -H "Content-Type: application/json" \
  -d '{
    "component_id": "TEST-001",
    "image_url": "https://example.com/test-component.jpg",
    "production_line": "Line-1",
    "operator_id": "OP-123",
    "timestamp": "2025-11-29T12:00:00Z"
  }'
```

### Production Agent Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/new-order \
  -H "Content-Type: application/json" \
  -d '{
    "order_id": "TEST-ORD-001",
    "customer_id": "CUST-TEST",
    "product_type": "precision-gear",
    "quantity": 100,
    "customization": {"required": false},
    "deadline": "2025-12-30",
    "priority": "medium"
  }'
```

### Maintenance Agent

This workflow runs automatically every 5 minutes. To test manually:
- Open the workflow in n8n
- Click "Execute Workflow" button
- Check execution log for results

---

## Make.com Alternative

If using Make.com instead of n8n:

1. **Conversion Required:** These JSON files are n8n-specific
2. **Manual Recreation:** Use the node descriptions in `SIMULATION_DESIGN.md` to recreate in Make.com
3. **Module Mapping:**
   - n8n Webhook → Make.com Webhook
   - n8n HTTP Request → Make.com HTTP module
   - n8n Function → Make.com Custom JavaScript
   - n8n Airtable → Make.com Airtable modules
   - n8n Slack → Make.com Slack modules

4. **Export from Make.com:** Once built, export as Blueprint for sharing

---

## Workflow Templates

### Basic Node Structure (n8n)

**Webhook Node:**
```json
{
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "parameters": {
    "path": "quality-check",
    "responseMode": "responseNode",
    "httpMethod": "POST"
  }
}
```

**OpenAI Node:**
```json
{
  "name": "OpenAI Vision",
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "url": "https://api.openai.com/v1/chat/completions",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "openAiApi",
    "method": "POST",
    "jsonParameters": true
  }
}
```

**Airtable Node:**
```json
{
  "name": "Log to Airtable",
  "type": "n8n-nodes-base.airtable",
  "parameters": {
    "operation": "append",
    "application": "YOUR_BASE_ID",
    "table": "Quality_Inspections"
  }
}
```

---

## Troubleshooting

### Common Issues

**1. Workflow fails with "Missing credentials"**
- Solution: Configure all credential nodes before activating
- Check: Credentials are valid and have correct permissions

**2. Webhook returns 404**
- Solution: Ensure workflow is activated (toggle switch ON)
- Check: Webhook path matches your request URL

**3. OpenAI API errors**
- Solution: Verify API key is valid and has credits
- Check: Request body format matches OpenAI requirements
- Rate Limit: Add "Wait" nodes between API calls (2-5 seconds)

**4. Airtable connection fails**
- Solution: Verify Base ID and Table names are exact
- Check: API key has read/write permissions
- Field Names: Must match exactly (case-sensitive)

**5. Data not flowing between nodes**
- Solution: Use "Execute workflow" to test step-by-step
- Check: Each node's output in execution log
- Expressions: Ensure {{$json.field_name}} references are correct

---

## Performance Optimization

### Tips for Production Use

1. **Error Handling:** Add "Error Trigger" nodes to catch failures
2. **Retry Logic:** Use "Retry on Fail" settings for API calls
3. **Rate Limiting:** Add "Throttle" or "Wait" nodes to avoid API limits
4. **Logging:** Send execution data to dedicated logging table
5. **Monitoring:** Set up alerts for workflow failures (Slack/Email)

---

## Security Best Practices

1. **API Keys:** Never commit actual API keys to version control
2. **Environment Variables:** Use n8n's credential system
3. **Webhook Security:** Add authentication headers for production
4. **Data Validation:** Validate all incoming webhook data
5. **Access Control:** Restrict workflow editing to authorized users

---

## Next Steps

1. Import all three workflows into n8n
2. Configure credentials for all services
3. Create Airtable base with required tables
4. Set up Google Sheets with sensor simulation data
5. Test each workflow individually
6. Test inter-workflow communication
7. Build dashboard for visualization
8. Run demo scenarios from `SIMULATION_DESIGN.md`

---

## Support

For issues or questions:
- Review `SIMULATION_DESIGN.md` for detailed architecture
- Check n8n community forum: https://community.n8n.io/
- n8n documentation: https://docs.n8n.io/

---

**Last Updated:** November 29, 2025
