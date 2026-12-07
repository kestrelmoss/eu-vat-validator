# EU VAT Validator (remote MCP server)

Validate EU VAT numbers against the official EU VIES service from any MCP client. Returns valid/invalid plus the company name and address the member state shares. Hosted remote server, nothing to install. MIT license.

## Endpoint

```
https://evaluative-windbreak--eu-vat-validator-mcp.apify.actor/mcp
```

Transport: Streamable HTTP. Authentication: `Authorization: Bearer <your Apify API token>`. The server runs on Apify as a pay-per-request actor ($2 per 1,000 calls, billed to your own Apify account).

## Tool

`validate_eu_vat_number`

- Input: `vatNumber` (string), for example `IE6388047V`.
- Output: `status` (`VALID`, `INVALID`, or `UNAVAILABLE_RETRY` when VIES or a member-state service is down, so a timeout never reads as invalid), `valid`, `companyName`, `companyAddress`, `countryCode`, `vatNumber`, `consultationTime`.

## Quick test

```bash
curl -X POST https://evaluative-windbreak--eu-vat-validator-mcp.apify.actor/mcp \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"validate_eu_vat_number","arguments":{"vatNumber":"IE6388047V"}}}'
```

## Registry

Published in the official MCP Registry as `io.github.kestrelmoss/eu-vat-validator`; `server.json` in this repo is the published metadata.

## License

MIT, see [LICENSE](LICENSE).
