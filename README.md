# Agustin Saiz

**Backend & Distributed Systems Engineer · Open Source Maintainer**

I build Python infrastructure for FastAPI and Starlette. I’m especially interested in what happens when requests share state, a stream disconnects, or a transaction finishes while a query is still running.

## Projects I maintain

### [fastapi-cache-stable](https://github.com/agustin18/fastapi-cache)

I maintain this community fork of [fastapi-cache2](https://pypi.org/project/fastapi-cache2/). It keeps the `fastapi_cache` import path and adds opt-in parameter filtering and cache tags for in-memory and standalone Redis backends. I document migration behavior, test compatibility and publish releases on PyPI.

[PyPI](https://pypi.org/project/fastapi-cache-stable/) · [Migration guide](https://github.com/agustin18/fastapi-cache/blob/stable/MIGRATION.md) · [Release checks and artifacts](https://github.com/agustin18/fastapi-cache/blob/stable/docs/releases/RELEASE_STATUS_0.9.0.md)

### [fastapi-stream-lease](https://github.com/agustin18/fastapi-stream-lease)

I built this library to limit how many connections stay open across workers. It uses Redis leases to enforce per-user and global limits on SSE, LLM streams and WebSocket sessions.

[PyPI](https://pypi.org/project/fastapi-stream-lease/) · [Documentation](https://agustin18.github.io/fastapi-stream-lease/) · [Python Weekly #767](https://www.pythonweekly.com/p/python-weekly-issue-767-october-15-2026)

## Selected upstream contributions

| Project | Merged change |
| --- | --- |
| [FastStream #3317](https://github.com/ag2ai/faststream/pull/3317) | Fixed Kafka offset handling under manual acknowledgement and added [empty-batch regression coverage](https://github.com/ag2ai/faststream/pull/3317#discussion_r4590425540). |
| [ormar #2060](https://github.com/ormar-orm/ormar/pull/2060) | Serialized commit and rollback with queries on the same database connection. |
| [Mirascope #2988](https://github.com/Mirascope/mirascope/pull/2988) | Isolated context tokens across async tasks sharing a model instance. |
| [re-reselect #590](https://github.com/toomuchdesign/re-reselect/pull/590) | Replaced linear scans with a doubly linked list for constant-time LRU recency updates. |
| [CrossHair #674](https://github.com/pschanely/CrossHair/pull/674) | Preserved symbolic strings through f-string formatting. |
| [fpdf2 #2037](https://github.com/py-pdf/fpdf2/pull/2037) | Extended SVG image rendering and added [style and opacity tests](https://github.com/py-pdf/fpdf2/pull/2037#discussion_r4325731730). |

[Browse my merged upstream pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+is%3Amerged+author%3Aagustin18+-user%3Aagustin18&type=pullrequests)

## Earlier work

I wrote the [community didit-sdk 0.x series](https://github.com/agustin18/didit-sdk), now frozen. Didit maintains the [official Python SDK](https://github.com/didit-protocol/sdk-python).

---

[LinkedIn](https://www.linkedin.com/in/agustin-saiz-2bb8465b/) • [Email](mailto:agustinsaiz02@gmail.com)
