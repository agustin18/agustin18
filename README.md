# Agustin Saiz

I’m a backend engineer working mostly in Python. I build tools for FastAPI and Starlette, with a focus on caching and concurrency.

## Projects I maintain

**[fastapi-cache-stable](https://github.com/agustin18/fastapi-cache)** is a community fork of [fastapi-cache2](https://pypi.org/project/fastapi-cache2/). It keeps the `fastapi_cache` import path and lets you choose which parameters to exclude from cache keys. I maintain the compatibility tests, migration guide and PyPI releases.

[Docs](https://agustin18.github.io/fastapi-cache/) · [PyPI](https://pypi.org/project/fastapi-cache-stable/) · [Migration guide](https://github.com/agustin18/fastapi-cache/blob/stable/MIGRATION.md) · [Changelog](https://github.com/agustin18/fastapi-cache/blob/stable/CHANGELOG.md)

I built **[fastapi-stream-lease](https://github.com/agustin18/fastapi-stream-lease)** to limit how many streams a user can keep open across multiple workers. Redis leases track active SSE connections, LLM streams and WebSocket sessions.

[Docs](https://agustin18.github.io/fastapi-stream-lease/) · [PyPI](https://pypi.org/project/fastapi-stream-lease/) · [Python Weekly #767](https://www.pythonweekly.com/p/python-weekly-issue-767-october-15-2026)

## Contributions to other projects

I’ve worked on Kafka acknowledgements in [FastStream](https://github.com/ag2ai/faststream/pull/3317), transaction handling in [ormar](https://github.com/ormar-orm/ormar/pull/2060) and LRU cache performance in [re-reselect](https://github.com/toomuchdesign/re-reselect/pull/590). I’ve also contributed to [CrossHair](https://github.com/pschanely/CrossHair/pull/674) and [fpdf2](https://github.com/py-pdf/fpdf2/pull/2037).

[View merged pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+is%3Amerged+author%3Aagustin18+-user%3Aagustin18&type=pullrequests)

## Earlier work

I wrote the [community didit-sdk 0.x series](https://github.com/agustin18/didit-sdk), now frozen. Didit maintains the [official Python SDK](https://github.com/didit-protocol/sdk-python).

---

[LinkedIn](https://www.linkedin.com/in/agustin-saiz-2bb8465b/) • [Email](mailto:agustinsaiz02@gmail.com)
