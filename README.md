### Hi, I'm Mohsin

I'm a software engineer at SoftBuilds. There I built the subscription enforcement, billing and licensing for
[AI Refinery](https://www.airefinery.co/), a self-hosted LLM platform on Kubernetes and Azure, and
healthcare order fulfilment systems on Azure and .NET. In my own time I build open-source tools for
applications that use language models, and finish one project a week.

**Projects** (each README leads with its measured result, and says what broke)

- [grounded](https://github.com/mohsinaliwork686-rgb/grounded): document Q&A where every sentence
  cites its passage and a local NLI model checks it. On 47 labelled questions, none of the 19 its
  documents don't cover got an answer, and 2 of the 28 they do cover were refused
- [redflag](https://github.com/mohsinaliwork686-rgb/redflag): spots the support tickets about to go
  wrong from their whole history, and escalates them to Zendesk and Slack. With Claude Haiku it
  caught all 27 high-effort tickets in each of 3 runs, at a line measured on 100 labelled tickets
- [chatbridge](https://github.com/mohsinaliwork686-rgb/chatbridge): one assistant in a website widget, Slack,
  Telegram and Discord, with sources under every answer. All 54 signature cases pass, and it hands off every question
  the documents don't cover
- [ci-timeline](https://github.com/mohsinaliwork686-rgb/ci-timeline): finds the jobs that decide how long a GitHub
  Actions run takes. On 101 real runs, making the slowest job instant saved a median of just 9%
- [paperwork](https://github.com/mohsinaliwork686-rgb/paperwork): reads invoices, purchase orders and customer forms
  into typed fields, and marks the ones a person should check. On 90 labelled files, Claude Haiku read all 2,253
  fields right in each of 3 passes, and every pass flagged all 21 files that are wrong on purpose
- [agent-trace](https://github.com/mohsinaliwork686-rgb/agent-trace): every model call, tool call, retry and token an
  AI agent made, as OpenTelemetry spans with their cost. On a real Claude run its token counts matched the SDK's own
  spans on 6 of 6 calls
- [tablegate](https://github.com/mohsinaliwork686-rgb/tablegate): an MCP server in C# that lets AI assistants answer
  questions from a PostgreSQL database without changing anything or reading what they shouldn't. None of 78 recorded
  attack calls got through, and all 47 ordinary business questions ran
- [callbook](https://github.com/mohsinaliwork686-rgb/callbook): an AI phone receptionist that books appointments,
  takes messages and hands over to a person. 28 of 30 scripted calls ended right by voice and 30 of 30 in text, at about
  2.4 cents a call; it's still slow to answer, and the README says so
- [leadflow](https://github.com/mohsinaliwork686-rgb/leadflow): an n8n add-on that scores new enquiries with Claude
  against the business's own rules and files each one in HubSpot once. It matched the label on 97 of 100
  test leads, for about 2 cents in all
- [sqlclinic](https://github.com/mohsinaliwork686-rgb/sqlclinic): finds why a .NET app's SQL Server queries are slow,
  with an N+1 detector for EF Core, a Query Store reader and a report that found all five planted problems in a
  million-row app and none of their fixes. Each fix makes the typical call 7.7 to 26 times faster, measured with
  BenchmarkDotNet
- [rotadesk](https://github.com/mohsinaliwork686-rgb/rotadesk): staff scheduling for small
  businesses, one app for many of them, in ASP.NET Core and React. Of 10 simultaneous approvals of
  one swap, exactly one wins ([try it](https://rotadesk.onrender.com))
- [hookline](https://github.com/mohsinaliwork686-rgb/hookline): delivers webhooks reliably, even when
  the receiver is down. I broke its worker 16 ways on purpose, and each break fails the test meant
  for it
- [llm-router](https://github.com/mohsinaliwork686-rgb/llm-router): one endpoint for many language
  models. Of 10 expensive requests at once against a $1 cap, 3 were answered and 7 refused before
  reaching a model
- [semcache](https://github.com/mohsinaliwork686-rgb/semcache): caches model answers by meaning.
  "Orders over $35" and "under $35" score 0.995, so its benchmark shows where that goes wrong
- [evalboard](https://github.com/mohsinaliwork686-rgb/evalboard): compares two eval runs case by
  case. On ragsweep's runs the pass rate stayed at 90.3% while 2 questions broke and 2 were fixed
  ([try it](https://mohsinaliwork686-rgb.github.io/evalboard/))
- [ragsweep](https://github.com/mohsinaliwork686-rgb/ragsweep): measures which retrieval settings
  find the right passage. Keyword search trails embeddings mainly where the wording doesn't match
  the document (MRR 0.53 against 0.84)
- [helmdrift](https://github.com/mohsinaliwork686-rgb/helmdrift): shows what was changed by hand in
  a Kubernetes cluster, and which tool changed it
- [promptlint](https://github.com/mohsinaliwork686-rgb/promptlint): a linter for LLM prompt
  templates
- [contextlab](https://github.com/mohsinaliwork686-rgb/contextlab): plans a context window before
  it overflows ([try it](https://mohsinaliwork686-rgb.github.io/contextlab/))

**Contributions**

- [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis/pull/3313): fixed
  batched commands missing from the client's profiler, shipped in release 3.4.29,
  [lex range queries returning nothing for prefixes that look like numbers](https://github.com/seredis/StackExchange.Redis/pull/3334),
  and [batched reads ignoring the replica preference](https://github.com/seredis/StackExchange.Redis/pull/3554) in the 4.0 previews
- [Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4245): fixed
  two crashes in OpenAPI generation with inheritance, for generic subclasses and for
  [non-public Newtonsoft members](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4244),
  and marked [read-only](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4246) and
  [immutable](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4272) sets as unique,
  [stopped document filters' edits leaking into later requests](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4273),
  [described `IAsyncEnumerable<T>` responses as arrays with Newtonsoft.Json](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4247),
  and [prefixed the fields of a named `[FromForm]` parameter with its name, as MVC binds them](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4314);
  the first three shipped in v11.0.0
- [System.IO.Abstractions](https://github.com/TestableIO/System.IO.Abstractions/pull/1591): fixed the
  mock file system naming the Unix root drive `/:\` and listing it twice, shipped in v23.0.1,
  [recursive deletes removing locked files](https://github.com/TestableIO/System.IO.Abstractions/pull/1607),
  [whitespace-only names rejected on Linux and macOS](https://github.com/TestableIO/System.IO.Abstractions/pull/1608),
  and [`*.xls` also matching `.xlsx` files on .NET Core](https://github.com/TestableIO/System.IO.Abstractions/pull/1611);
  the last three shipped in v23.1.1
- [TUnit](https://github.com/thomhurst/TUnit/pull/7799): fixed `IsEquivalentTo` reporting an object
  as not equivalent to itself; shipped in v1.86.6
- [NPOI](https://github.com/nissl-lab/npoi/pull/2016): fixed whole-column references such as `A:B` stopping at the old
  `.xls` row limit in `.xlsx` files, and losing their `$` markers
- [NUnit.Analyzers](https://github.com/nunit/nunit.analyzers/pull/1052): fixed a false warning on correct tests that end
  in a custom extension method, open since 2024
- [Umbraco CMS](https://github.com/umbraco/Umbraco-CMS/pull/24662): made the Management API return a
  400 instead of a 500 for multilingual content created without any language variants, and
  [stopped a new composition from giving the types built on it duplicate property aliases](https://github.com/umbraco/Umbraco-CMS/pull/24768),
  and [kept culture and property lookups case-insensitive after a distributed-cache round trip](https://github.com/umbraco/Umbraco-CMS/pull/24842)
- [langgraph-redis](https://github.com/redis-developer/langgraph-redis/pull/241): fixed LangGraph store lookups
  breaking on keys with quotes or edge whitespace, and
  [one invalid key or namespace failing a whole batch partway through](https://github.com/redis-developer/langgraph-redis/pull/262)
- [RedisVL](https://github.com/redis/redis-vl-python/pull/893): fixed `fetch()` on HASH indexes
  crashing with `UnicodeDecodeError` on binary vector fields when the client uses `decode_responses=True`,
  and [the Google GenAI vectorizer retrying errors the SDK raises before sending a request](https://github.com/redis/redis-vl-python/pull/917);
  both shipped in v0.35.0
- [graphql-code-generator](https://github.com/dotansimha/graphql-code-generator/pull/11106): fixed
  generated code that did not compile for a project with no queries yet, shipped in `client-preset`
  7.0.0, and [enums mapped to objects typed as `null`](https://github.com/dotansimha/graphql-code-generator/pull/11116)
  in resolvers, shipped in `typescript-resolvers` 7.0.1, and
  [utility types generated above the imports](https://github.com/dotansimha/graphql-code-generator/pull/11120),
  shipped in `typescript-operations` 7.0.2
- [Authlib](https://github.com/authlib/authlib/pull/1009): fixed expired `client_credentials` tokens
  not being renewed, [renewed tokens losing `access_token_params`](https://github.com/authlib/authlib/pull/1026),
  and [renewals sent with no URL when the token URL was only given to `fetch_token`](https://github.com/authlib/authlib/pull/1081)
- [Tornado](https://github.com/tornadoweb/tornado/pull/3875): stopped adding `Vary: Accept-Encoding`
  to responses it never compresses, and fixed WSGI apps failing on
  [unusual `Host` headers](https://github.com/tornadoweb/tornado/pull/3865)
- [redis-py](https://github.com/redis/redis-py/pull/4466): documented the connection pool limit
  and `BlockingConnectionPool`

**Now:** an order backend on Azure that neither loses an order nor handles one twice, and more fixes to the open-source
libraries I use, with several pull requests waiting for review.

More about me and my work: [mohsinaliwork686-rgb.github.io](https://mohsinaliwork686-rgb.github.io)
