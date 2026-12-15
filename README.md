ChronoMetricLock Vortex Tri-Rail Core™ (QDS Notary API)

Stateless, zero-persistence RFC 8032 Ed25519, Bitcoin SHA256d, and 5-chain EVM cryptographic integrity receipts in < 4.0 µs with 0% diagnostic CPU and 0 MB disk footprint.
Engineered by The Quantum Doughnut Shop LLC (Missoula, Montana), Vortex Tri-Rail Core replaces passive wall-clock timestamp logging with microprocessor-governed differential mathematics (UTC / TCK / UPT) and a moving-target asynchronous calendar—eliminating static replay vectors and zero-PII data-at-rest risk.
* Live Storefront & Docs: https://shy-term-fdda.mlee-ab3.workers.dev/
* Remote MCP Endpoint (JSON-RPC 2.0): https://shy-term-fdda.mlee-ab3.workers.dev/mcp
* Free Evaluation Key: qds-trial-25 (25 free seals)
* Buy 10,000 API Seals ($25): Instant Checkout via Polar.sh

Verified Core Performance

* < 4.0 µs Core Seal Execution: Governed by hardware microprocessor clock differentials rather than passive system clock reads.
* 0% Diagnostic CPU & 0 MB Disk Persistence: Runs strictly in volatile RAM (17–87 MB), storing zero user or financial data on disk.
* Multi-Continent & Multi-Rail Validated: Verified end-to-end across US (Iowa) and EU (Amsterdam) deployments alongside banking, vector compute, and cloud SQL pipelines.

Live API Endpoints


Method	Endpoint	Description
POST
	/v1/btc-receipt	Stateless Bitcoin SHA256d + Vortex Tri-Rail + RFC 8032 Ed25519 receipt
POST
	/v1/multichain-seal	Parallel 5-chain EVM integrity notary seal
POST
	/v1/seal	Edge cryptographic preflight integrity seal
POST
	/v1/queue-block	Sequential fair-queue cryptographic lock
GET/POST
	/mcp	MCP JSON-RPC 2.0 discovery & tool execution (initialize, tools/list)
GET
	/.well-known/mcp.json	Standard MCP discovery manifest
GET
	/openapi.json	OpenAPI 3.1.0 specification
GET
	/llms.txt	Plain-text LLM crawler & agent quickstart


Quickstart Examples (Free Key: qds-trial-25)


1. curl

bash
curl -X POST https://shy-term-fdda.mlee-ab3.workers.dev/v1/seal \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: qds-trial-25" \
  -d '{"payload":"audit-event-001"}'


2. Python

python
import requests

resp = requests.post(
    "https://shy-term-fdda.mlee-ab3.workers.dev/v1/btc-receipt",
    headers={"X-Api-Key": "qds-trial-25"},
    json={"payload": "trade-order-9842"},
    timeout=5,
)
print(resp.json())


3. C# (.NET / QuantConnect Lean)

csharp
using System.Net.Http;
using System.Text;

using var client = new HttpClient();
client.DefaultRequestHeaders.Add("X-Api-Key", "qds-trial-25");

var content = new StringContent("{\"payload\":\"order-fill-101\"}", Encoding.UTF8, "application/json");
var response = await client.PostAsync("https://shy-term-fdda.mlee-ab3.workers.dev/v1/seal", content);
var receipt = await response.Content.ReadAsStringAsync();


Connect Any MCP Client

Add the remote endpoint directly to Claude Desktop, Cursor, Windsurf, or any MCP-compatible agent:
json
{
  "mcpServers": {
    "qds-notary": {
      "url": "https://shy-term-fdda.mlee-ab3.workers.dev/mcp"
    }
  }
}


Pricing & Autonomous Agent Payments

* Free Trial: 25 seals included with X-Api-Key: qds-trial-25.
* 10,000 API Seals ($25 one-time pack): Purchase via Polar.sh for instant qds_... API key delivery.
* Autonomous Agent Pay-Per-Call (Coinbase x402): $0.003 USDC per seal on Base (eip155:8453)—automatically advertised on 402 Payment Required responses.
