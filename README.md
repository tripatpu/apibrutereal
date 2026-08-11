# API Recon Toolkit

A two-part toolkit for API endpoint discovery and result filtering during bug bounty and authorized penetration testing.

---

## Files

| File | Purpose |
|---|---|
| `apispecs-wordlist.txt` | 184,315 unique fuzzing paths for ffuf / feroxbuster / gobuster |
| `ffuf_filter.py` | Post-scan false-positive filter for ffuf JSON output |

---

## Wordlist — `apispecs-wordlist.txt`

### Coverage

**API Specifications:** OpenAPI/Swagger (v2, v3, v3.1), RAML, API Blueprint, AsyncAPI, Arazzo, GraphQL SDL, gRPC/Protobuf, Smithy, TypeSpec, WSDL/SOAP, JSON Schema, JSON-RPC, XML-RPC.

**Consoles & Documentation:** Swagger UI, GraphiQL, GraphQL Playground, Voyager, Altair, Redoc, RapiDoc, Scalar, Stoplight, Postman, Insomnia. All with prefix (`/api`, `/internal`, `/admin`, `/gateway`, etc.) and version (`/v1`-`/v3.1`) permutations, plus per-microservice patterns like `/user-service/swagger-ui.html`.

**REST API Patterns:** 22 prefixes x 15 versions x 350+ nouns, plus sub-resource combos (`/api/v1/users/profile`), CRUD action endpoints, and file extension variants (.json, .yaml, .bak, .old, .sql, .env, etc.).

**MCP (Model Context Protocol):** 305 paths covering tools, resources, prompts, SSE transport, server discovery, known MCP server implementations (filesystem, postgres, slack, github, stripe, kubernetes, etc.).

**AI / LLM Vendors:** Full endpoint maps for OpenAI, Anthropic, Google Gemini/Vertex, Azure OpenAI, AWS Bedrock, Cohere, Hugging Face, Mistral, Stability AI, Replicate, Together AI, Groq, DeepSeek, xAI/Grok, Fireworks, Ollama, vLLM, LiteLLM. Plus LangChain/LangServe/LangSmith, MLflow, Weights & Biases, and AI gateway/proxy patterns.

**Vector Databases:** Pinecone, Weaviate, Qdrant, ChromaDB, Milvus endpoints.

**Agent Frameworks:** CrewAI, AutoGPT, Dify, FlowiseAI, n8n, Zapier, Semantic Kernel, AutoGen.

**Model Serving:** TensorFlow Serving, TorchServe, Triton, BentoML, Seldon, KServe, Ray Serve, SageMaker.

**`.well-known` Directory:** 137 paths including OpenID, OAuth, JWKS, `ai-plugin.json`, `llms.txt`, `mcp.json`, `agent.json`, WebAuthn/passkeys, DID, ACME, Matrix, Fediverse, Apple/Android app linking.

**Cloud & Infrastructure:** AWS metadata, GCP computeMetadata, Azure IMDS, Kubernetes API (namespaced resources across 6 namespaces), Docker, Consul, Vault, etcd, Eureka.

**Framework-specific:** Spring Boot Actuator (30+ endpoints), Laravel Telescope/Horizon/Nova, Django Debug Toolbar, Rails Info, ASP.NET Elmah/SignalR, FastAPI docs, Go pprof, WordPress REST API, and more.

**Sensitive Files:** .env variants, git metadata, config files, database dumps, source maps, package manifests, SSH keys, backup files.

### Usage

```bash
# Basic scan
ffuf -u https://target.com/FUZZ -w apispecs-wordlist.txt -o scan.json -of json

# With rate limiting and status filtering
ffuf -u https://target.com/FUZZ -w apispecs-wordlist.txt -o scan.json -of json \
     -rate 100 -mc 200,201,204,301,302,401,403,405,500

# Multiple hosts
ffuf -u HOSTFUZZ/FUZZ -w hosts.txt:HOSTFUZZ -w apispecs-wordlist.txt:FUZZ \
     -o scan.json -of json
```

---

## Filter — `ffuf_filter.py`

Zero external dependencies (colorama optional for colored output).

### Filter Pipeline (6 stages)

1. **Baseline soft-404** — Auto-detects the most common `content_length` among 404 responses and removes all matches. Requires 3+ occurrences at 10%+ frequency to activate. Exempts 204 and 3xx responses. Override with `--baseline-length N`.

2. **Status code** — Keeps actionable codes: 2xx, 3xx, 401, 403, 405, 406, 415, 422, 426, 429, 500, 502, 503. Drops 400, 404, 410, 501, 505. Override with `--keep-status`.

3. **Redirect traps** — Drops 300-308 responses redirecting to `/login`, `/`, `/home`, `/index.html`, `/signin`, `/oauth`, `/sso`, `/auth`, `/cas`, `/adfs`, `/saml`, `/openid`.

4. **Minimum size** — Drops responses under 50 bytes (exempting 204 and 3xx). Override with `--min-size`.

5. **Extension filter** — Optionally drops static assets. Enable with `--remove-extensions .js,.css,.png,.jpg,.gif,.ico,.svg`.

6. **Rarity scoring** — Scores each result 1-10 by content-length frequency (1 = unique/most interesting, 10 = most common). Filter with `--threshold N` to keep only rare responses.

### Output (3 formats simultaneously)

- **Console table** — Colorized display with URL, status, length, rarity bar, redirect location
- **`filtered_urls.txt`** — Raw URL list, one per line, ready for re-testing
- **`filtered_output.json`** — Clean JSON with only surviving results

### Usage

```bash
# Basic — auto-detect baseline, default filters
python ffuf_filter.py scan.json

# Aggressive — only keep unique/rare responses, drop static assets
python ffuf_filter.py scan.json --threshold 3 --remove-extensions .js,.css,.png,.ico

# Manual baseline — you know the 404 page is 1234 bytes
python ffuf_filter.py scan.json --baseline-length 1234

# Debug — see every dropped item and why
python ffuf_filter.py scan.json --verbose

# Custom status codes + small responses allowed
python ffuf_filter.py scan.json --keep-status 200,403,500 --min-size 0

# Full pipeline
ffuf -u https://target.com/FUZZ -w apispecs-wordlist.txt -o scan.json -of json && \
python ffuf_filter.py scan.json --threshold 5 --remove-extensions .js,.css,.png --verbose
```

### All Options

```
positional arguments:
  input                 Path to ffuf JSON output file

options:
  --baseline-length N   Manually set soft-404 content_length baseline
  --keep-status CODES   Comma-separated status codes to keep
  --min-size N          Drop responses smaller than N bytes (default 50)
  --threshold 1-10      Keep only rarity score <= N (1 = rarest, 10 = all)
  --remove-extensions   Comma-separated extensions to drop
  --output-urls FILE    Raw URL list path (default filtered_urls.txt)
  --output-json FILE    Filtered JSON path (default filtered_output.json)
  --sort FIELD          Sort by: rarity, status, length, url (default rarity)
  --verbose, -v         Print every dropped result with reason
```

---

## Recommended Workflow

```
1. Scan        ffuf -u https://target.com/FUZZ -w apispecs-wordlist.txt -o raw.json -of json
2. Filter      python ffuf_filter.py raw.json --threshold 5 --remove-extensions .js,.css,.png,.ico -v
3. Review      cat filtered_urls.txt
4. Deep dive   ffuf -u https://target.com/FUZZ -w filtered_urls.txt -mc all -ac
```
