# Contributing to PeerGlass

Thank you for your interest in contributing to PeerGlass! 🎉

PeerGlass is an open-source Internet Resource Intelligence platform that queries
all 5 Regional Internet Registries simultaneously using RDAP (RFC 7480–7484).
Every contribution — code, documentation, bug reports, ideas — makes it better
for the global networking community.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Ways to Contribute](#ways-to-contribute)
3. [Development Setup](#development-setup)
4. [Project Structure](#project-structure)
5. [Running the Tests](#running-the-tests)
6. [Submitting a Pull Request](#submitting-a-pull-request)
7. [Adding a New MCP Tool](#adding-a-new-mcp-tool)
8. [Adding a New REST Endpoint](#adding-a-new-rest-endpoint)
9. [Coding Standards](#coding-standards)
10. [Getting Help](#getting-help)

---

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).
By participating, you agree to uphold these standards. Please report unacceptable
behaviour to the maintainers via GitHub Issues.

---

## Ways to Contribute

You do not need to write code to contribute. We welcome:

- **Bug reports** — unexpected query results, API errors, broken tools
- **Feature requests** — new MCP tools, new REST endpoints, new data sources
- **Documentation** — improve the README, DEMO.md, or inline docstrings
- **Example queries** — real-world workflows that showcase PeerGlass capabilities
- **Testing** — additional integration test fixtures and edge cases
- **Translations** — README translations for non-English communities
- **Community support** — answering questions in GitHub Discussions

---

## Development Setup

### Prerequisites

- Python 3.10 or higher
- `git`
- Internet access (for integration tests)

### Steps

```bash
# 1 — Fork the repo on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/peerglass
cd peerglass

# 2 — Create a virtual environment
python -m venv .venv
source .venv/bin/activate       # macOS / Linux
.venv\Scripts\activate          # Windows

# 3 — Install in editable mode with all dev dependencies
pip install -e .

# 4 — Verify the static test suite passes (no internet needed)
python test_peerglass.py

# 5 — Verify integration tests pass (requires internet)
python test_integration.py
```

Both test suites must pass before you open a pull request.

---

## Project Structure

```
peerglass/
├── server.py          ← MCP server — 17 @mcp.tool() decorators
├── api.py             ← FastAPI REST layer — 15 endpoints
├── rir_client.py      ← All async HTTP calls (RDAP, RPKI, BGP, PeeringDB)
├── normalizer.py      ← Unify RDAP responses across 5 RIRs
├── formatters.py      ← Markdown and JSON output formatting
├── cache.py           ← In-memory TTL cache with per-tool tiers
├── models.py          ← Pydantic v2 data models
├── test_peerglass.py  ← Unit/static test suite (no internet)
├── test_integration.py← Live integration tests (requires internet)
├── pyproject.toml     ← Package metadata and dependencies
├── DEMO.md            ← Live demo guide
├── CONTRIBUTING.md    ← This file
└── CODE_OF_CONDUCT.md ← Community standards
```

### How Data Flows

```
User query (natural language or REST)
    │
    ▼
server.py (MCP) or api.py (REST)
    │
    ▼
rir_client.py   ← asyncio.gather() across all 5 RIRs simultaneously
    │
    ├── RDAP endpoints (AFRINIC, APNIC, ARIN, LACNIC, RIPE NCC)
    ├── RPKI (rpki.cloudflare.com)
    ├── BGP  (stat.ripe.net)
    └── IXP  (peeringdb.com)
    │
    ▼
normalizer.py   ← Unify divergent RDAP schemas into one structure
    │
    ▼
formatters.py   ← Render as Markdown (human) or JSON (machine)
    │
    ▼
Response to user
```

---

## Running the Tests

### Static / Unit Tests (no internet required)

```bash
python test_peerglass.py
```

Checks: compile, branding, RDAP URLs, protocol headers, MCP name,
tool count (must be 17), REST routes (must be 15), FastAPI runtime, README.

Expected output ends with:
```
✅ ALL TESTS PASSED — 0 errors
  Python files: 7  |  MCP tools: 17  |  REST endpoints: 15
```

### Integration Tests (requires internet)

```bash
python test_integration.py
```

Makes real HTTP calls using stable fixtures:
- Cloudflare AS13335 / 1.1.1.0/24
- Google AS15169 / 8.8.8.0/24

All assertions check real data, not just HTTP 200.

### Running the REST API for Manual Testing

```bash
uvicorn api:app --host 0.0.0.0 --port 8000 --reload
# Interactive docs at http://localhost:8000/docs
```

---

## Submitting a Pull Request

1. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes.** Follow the [Coding Standards](#coding-standards) below.

3. **Run both test suites:**
   ```bash
   python test_peerglass.py
   python test_integration.py
   ```

4. **If you added a new MCP tool**, update the tool count assertion in `test_peerglass.py`:
   ```python
   # Change 17 to the new total
   assert count == 18, f"Expected 18, found {count}"
   ```
   And update `README.md` tool count references.

5. **Update `DEMO.md`** if your contribution adds a new user-facing capability.

6. **Commit with a clear message:**
   ```bash
   git commit -m "feat: add rir_route_leak_detect tool for BGP route leak identification"
   ```
   Use conventional commit prefixes: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`

7. **Push and open a PR** against the `main` branch.

8. **Describe your PR clearly:**
   - What does it do?
   - Which tools/endpoints/files are affected?
   - Does it require any new external API calls?
   - Include example queries/outputs if adding a new tool.

---

## Adding a New MCP Tool

New tools live in `server.py`. Follow this pattern:

```python
class MyNewInput(BaseModel):
    resource: str = Field(description="IP prefix or ASN, e.g. '1.1.1.0/24' or 'AS13335'")
    format: ResponseFormat = ResponseFormat.MARKDOWN

@mcp.tool(
    description="One-line description of what this tool does and when to use it."
)
async def rir_my_new_tool(params: MyNewInput) -> str:
    """
    Longer docstring shown to the AI model as context.
    Explain what data this returns and what the user will see.
    """
    result = await rir_client.run_my_new_function(resource=params.resource)
    if params.format == ResponseFormat.JSON:
        return formatters.to_json(result)
    return formatters.format_my_new_tool_md(result)
```

**Checklist for a new tool:**
- [ ] Add the `@mcp.tool()` decorator in `server.py`
- [ ] Add the async fetch function in `rir_client.py`
- [ ] Add a Pydantic model in `models.py` if needed
- [ ] Add a formatter function in `formatters.py`
- [ ] Add the corresponding REST endpoint in `api.py`
- [ ] Update the tool count in `test_peerglass.py`
- [ ] Update the tool count in `README.md` (search "17 tools")
- [ ] Add an example query to `DEMO.md`

---

## Adding a New REST Endpoint

New endpoints live in `api.py`. Follow this pattern:

```python
@app.get(
    "/v1/my-endpoint/{resource}",
    tags=["Category"],
    summary="Short summary shown in Swagger UI",
)
async def my_endpoint(
    resource: str,
    fmt: str = FORMAT_QUERY,
):
    """
    Full docstring shown in Swagger UI ReDoc.
    Describe parameters, return format, and example values.

    **Examples:** `AS13335`, `1.1.1.0/24`
    """
    result = await rir_client.run_my_new_function(resource=resource)
    md  = formatters.format_my_new_tool_md(result)
    jsn = formatters.to_json(result)
    return _resp(md, jsn, fmt)
```

Also add the route string to the `routes` list in `test_peerglass.py` (Test 8).

---

## Coding Standards

### Python Style
- Follow **PEP 8**. Use 4-space indentation.
- All functions must have **docstrings**.
- Use **type hints** throughout.
- Use `async def` for all I/O functions in `rir_client.py`.
- Use `httpx.AsyncClient` for all HTTP calls — never `requests`.

### RDAP Protocol
- All registry queries **must use RDAP** (not WHOIS).
- Always set the `Accept: application/rdap+json` header.
- Always set `User-Agent: peerglass/1.0.0 (PeerGlass RDAP+BGP+RPKI client)`.
- Use the IANA Bootstrap (`data.iana.org/rdap/`) for auto-routing where possible.

### Branding
- The product name is **PeerGlass** (capital P, capital G, one word).
- The MCP server name is `"peerglass"` (lowercase).
- Do **not** use "Multi-RIR WHOIS", "rir_whois_mcp", or "WHOIS MCP" anywhere.
- Where RIPE Stat's `historical-whois` endpoint is referenced, always note it is RIPE Stat's own naming.

### Caching
- Every new `rir_client` function must use the cache. Choose the right TTL tier:
  - Live/monitoring data: no cache
  - BGP/routing: 5 minutes
  - RPKI: 15 minutes
  - RDAP registry: 1 hour
  - Historical/audit: 6–12 hours
  - Daily stats: 24 hours

### Error Handling
- Always handle `httpx.TimeoutException`, `httpx.ConnectError`, and HTTP 4xx/5xx.
- Return structured error information, never raise unhandled exceptions to the MCP layer.
- Log meaningful messages — avoid silent failures.

---

## Getting Help

- **GitHub Discussions:** https://github.com/duksh/peerglass/discussions — best for questions
- **GitHub Issues:** https://github.com/duksh/peerglass/issues — for bugs and feature requests
- **README:** https://github.com/duksh/peerglass#readme — full documentation
- **DEMO.md:** https://github.com/duksh/peerglass/wiki/PeerGlass-Demo — example queries

---

Thank you for contributing to PeerGlass and to the global networking community. 🌍🌏🌎
