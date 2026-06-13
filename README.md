[Design Pickle API   Professional Design Request Automation](https://apify.com/alizarin_refrigerator-owner/design-pickle-api---professional-design-request-automation?fpr=data)

# Design Pickle - Professional Design Request Automation

Submit, track, and manage professional design requests via Design Pickle API. Perfect for agencies and businesses that need to automate their design request workflows.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Design Pickle integration key (X-API-Key). Get this from your Design Pickle admin settings.

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "fileUrls": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "list_requests",
  "apiKey": "YOUR_API_KEY_HERE",
  "fileUrls": [],
  "statusFilter": "all",
  "maxResults": 20,
  "batchItems": []
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"list_requests"` | Yes* | Operation to perform |
| `apiKey` | string | - | Yes* | Your Design Pickle integration key (X-API-Key). Get this from your Design Pickle admin settings. |
| `requestId` | string | - | No | Design Pickle request ID for get/update/cancel/complete operations |
| `requestTypeId` | string | - | No | Request type ID for filtering or creating requests |
| `brandId` | string | - | No | Brand ID to associate with the design request |
| `title` | string | - | No | Title/name for the design request |
| `description` | string | - | No | Detailed description of what you need designed. Be specific about dimensions, colors, style, etc. |
| `dimensions` | string | - | No | Desired dimensions (e.g., '1080x1080', '1920x1080') |
| `fileUrls` | array | `[]` | No | URLs to reference images, logos, or assets (one per line) |
| `additionalNotes` | string | - | No | Extra notes or instructions for the designer |
| `statusFilter` | string | `"all"` | No | Filter requests by status when listing |
| `maxResults` | integer | `20` | No | Maximum number of results to return |
| `batchItems` | array | `[]` | No | Array of request items for batch creation. Each should have: title, description, requestTypeId, brandId |
| `webhookUrl` | string | - | No | URL to send results to (Zapier, Make, n8n, etc.) |
| `demoMode` | boolean | `true` | No | Run with sample data (no API key required) to test the actor |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Design Operation | Each design request operation (create, list, update, etc.) | $0.02 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**