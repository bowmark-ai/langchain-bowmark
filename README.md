# langchain-bowmark

LangChain tools for [Bowmark](https://bowmark.ai). Bowmark turns websites into typed
functions an AI agent can call: search, prices, availability, quotes, bookings, reading
a page. Your agent looks up the functions it needs, writes a short script against them,
and Bowmark runs it on the live sites and returns structured data. The agent never
drives a browser itself.

Jigs: small pages built on Bowmark and published for anyone to use. Each one runs with your own logins on the sites it lists, and your agent can search, open and publish them. Browse the store at https://bowmark.ai/jigs.

Full guide: [bowmark.ai/docs/langchain](https://bowmark.ai/docs/langchain)

## Install

```bash
pip install langchain-bowmark
```

Create an API key at [bowmark.ai/dashboard/keys](https://bowmark.ai/dashboard/keys)
(new accounts start with 300 free runs) and export it:

```bash
export BOWMARK_API_KEY="bmk_..."
```

## Tools

| Tool | What it does |
|---|---|
| `bowmark_get_library` | Returns the typed functions for a task or a site, with types and examples. Read-only, free, touches no site. |
| `bowmark_run` | Runs a short async JavaScript script against those functions on the live sites. Returns `{ok, status, result, logs, error}`. |

`BowmarkToolkit` returns both, sharing one key.

## Use with an agent

```python
from langchain.agents import create_agent
from langchain_bowmark import BowmarkToolkit

agent = create_agent(
    "openai:gpt-5.6-luna",
    tools=BowmarkToolkit().get_tools(),
    system_prompt=(
        "You can act on live websites through Bowmark. Call bowmark_get_library with what "
        "the user wants to do, write a short script against the functions it returns, and "
        "execute it with bowmark_run. Answer from the run's result."
    ),
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What is the top story on Hacker News right now?"}]}
)
print(result["messages"][-1].content)
```

## Call the tools directly

```python
from langchain_bowmark import BowmarkGetLibrary, BowmarkRun

print(BowmarkGetLibrary().invoke({"query": "read a web page"}))
print(BowmarkRun().invoke({"script": 'return (await bowmark.read.page("https://example.com")).title;'}))
```

## How do I give a LangChain agent reliable access to websites?

Give it the two tools above. The agent asks `bowmark_get_library` which typed functions cover its task, writes a short script against them, and runs it with `bowmark_run`. The result comes back as JSON the agent can read, so it does not parse pages or control a browser.

This script ran on 2026-12-25 with `langchain-bowmark` from PyPI and a Bowmark API key. It asks for shopping offers across stores:

```python
from langchain_bowmark import BowmarkRun

script = """
const r = await bowmark.retail.search({ query: "sony wh-1000xm5" });
return r.results.slice(0, 3).map(x => ({ store: x.store, price: x.price, inStock: x.inStock }));
"""
print(BowmarkRun().invoke({"script": script}))
```

```json
{"ok": true, "status": "ok", "result": [
  {"price": 249.99, "store": "bestbuy", "inStock": false},
  {"price": 269.89, "store": "walmart", "inStock": true},
  {"price": 293.99, "store": "walmart", "inStock": true}], "error": null}
```

Check `ok` and `error` on every run. A failed run returns `ok: false` with the error text, so the agent can change the script and retry. Every account starts with 300 free runs. More jobs: [Give a LangChain agent access to websites](https://bowmark.ai/use-cases/langchain-agent-website-access).

## Development

```bash
uv venv && uv pip install -e . --group test
pytest tests/unit_tests
BOWMARK_API_KEY=... pytest tests/integration_tests
```

## License

MIT
