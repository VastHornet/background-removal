[Background Removal](https://apify.com/vivid_astronaut/background-removal?fpr=data)

# Professional Background Removal - AI Powered

Remove backgrounds from images in 5 seconds using AI. Perfect for e-commerce, portraits, and product photos. Supports transparent or custom background colors.

## Features

- **Fast Processing**: Lightning-fast professional background removal - ai powered powered by Azure
- **Reliable**: 99.9% uptime with automatic failover
- **Scalable**: Handle single requests or bulk operations
- **Secure**: Enterprise-grade security with API key authentication
- **Well Documented**: Comprehensive API documentation and examples

## Use Cases

- **Content Generation**: Automate content creation workflows
- **Data Analysis**: Extract insights from unstructured data
- **Automation**: Integrate AI capabilities into your apps

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrl` | string | No | URL of the image to process |
| `imageUrls` | array | No | Array of image URLs for batch processing |
| `outputFormat` | string | No | Output image format |
| `backgroundColor` | string | No | New background color (transparent, white, or hex) |

## Output Format

```
{
  "success": true,
  "result": { ... },
  "timestamp": "2026-01-07T00:00:00Z"
}
```

## Code Examples

### JavaScript (Node.js)

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });

const input = {
  "imageUrl": "example_imageUrl",
  "imageUrls": [],
  "outputFormat": "png",
  "backgroundColor": "transparent"
};

const run = await client.actor("vivid_astronaut/background-removal").call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

run_input = {
  "imageUrl": "example_imageUrl",
  "imageUrls": [],
  "outputFormat": "png",
  "backgroundColor": "transparent"
}

run = client.actor("vivid_astronaut/background-removal").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### cURL

```
curl -X POST "https://api.apify.com/v2/acts/vivid_astronaut~background-removal/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "imageUrl": "example_imageUrl",
  "imageUrls": [],
  "outputFormat": "png",
  "backgroundColor": "transparent"
}'
```

## Pricing

**Model**: Pay per result
**Price**: $0.020 per result

You only pay for successful results. Platform usage costs are included.

## API Documentation

Full API documentation is available at:

- [Apify API Reference](https://docs.apify.com/api/v2)
- [Actor API Endpoints](https://docs.apify.com/api/v2#/reference/actors)

## Support

- **Issues**: Report bugs via Apify Console
- **Documentation**: [Apify Docs](https://docs.apify.com)
- **Community**: [Apify Discord](https://discord.gg/apify)

## Version History

See ./CHANGELOG.md for version history.

---

*Powered by Azure Cloud Infrastructure*