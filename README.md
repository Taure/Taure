# Daniel Widgren

I build production tooling for Erlang/OTP: a web framework, a database layer, a job queue and the CI and supply-chain tools around them. Uppsala, Sweden. [Widgrens IT](https://widgrensit.com).

## The stack

| Project | What it is |
| --- | --- |
| [Nova](https://github.com/novaframework/nova) | Web framework on Cowboy |
| [Kura](https://github.com/Taure/kura) | Ecto-style database layer: schemas, changesets, queries, migrations. PostgreSQL and SQLite |
| [Shigoto](https://github.com/Taure/shigoto) | PostgreSQL job queue: retries, cron, unique jobs, batches. No Redis |
| [minato](https://github.com/Taure/minato) | PostgreSQL client, pure Erlang |
| [asobi](https://github.com/widgrensit/asobi) | Multiplayer game backend built on all of the above |

## Tools

| Project | What it is |
| --- | --- |
| [rebar3_audit](https://github.com/Taure/rebar3_audit) | Check dependencies against the GitHub Advisory Database |
| [rebar3_mutate](https://github.com/Taure/rebar3_mutate) | Mutation testing: does your test suite notice when the code changes? |
| [rebar3_semver](https://github.com/Taure/rebar3_semver) | Which version bump does this change need? Diffs the public API |
| [erlang-ci](https://github.com/Taure/erlang-ci) | Reusable GitHub Actions CI: tests, Dialyzer, eqWAlizer, SBOM, releases |
| [proctor](https://github.com/Taure/proctor) | Split Common Test and EUnit runs across CI jobs by run time |

## Also

[seki](https://github.com/Taure/seki) (circuit breakers and rate limiters) · [hikyaku](https://github.com/Taure/hikyaku) (email) · [rebar3_kura](https://github.com/Taure/rebar3_kura) (migrations from schema changes) · [opentelemetry_kura](https://github.com/Taure/opentelemetry_kura)

Experimental: [gakudan](https://github.com/Taure/gakudan) (multi-agent LLM orchestration) · [fuin](https://github.com/Taure/fuin) (MLS, RFC 9420; not independently audited) · [tsuzuki](https://github.com/Taure/tsuzuki) (durable gen_statem)
