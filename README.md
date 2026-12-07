# Hi, I'm Ravi

Senior software engineer in Austin, Texas. I build machine-learning and
backend systems that run real operations, and open-source tools that make
AI coding agents easier to trust.

## At work

I lead the machine-learning side of a forecasting product on Vertex AI:
backtests against a seasonal baseline, a promotion gate before any model
ships, and accuracy tracked per site. I also shipped its screens and APIs
end to end (React, Java/Spring Boot, BigQuery).

Before that I worked on identity and access management: the authentication
and authorization services that decide, in milliseconds, who and what is
allowed to do something. In all, 10+ years of backend and platform work
across retail, banking, healthcare and automotive. Employers and dates are
on [LinkedIn](https://www.linkedin.com/in/ravifull/).

## Open source

Four tools for one question: can you trust what a coding agent did?

- **[trysquare](https://github.com/ravistakumar/trysquare)** checks whether
  the tests would notice if the new code were wrong: mutation testing on the
  changed lines, a diff of the test suite against the base commit, and the
  evidence behind the verdict. A CLI, an MCP server and a GitHub Action.
- **[jackstay](https://github.com/ravistakumar/jackstay)** runs agent work as
  stages that survive a crash, with approvals tied to the exact commit you
  saw and a hash-chained record that `jackstay verify` checks.
- **[holdfast](https://github.com/ravistakumar/holdfast)** keeps what an
  agent learned and where it left off: one append-only, checksummed log per
  namespace, served over HTTP, MCP and a CLI.
- **[charthouse](https://github.com/ravistakumar/charthouse)** tells an agent
  what the code doesn't say: the rules, decisions, owners and past incidents
  for the files it is about to change, each with its source.

All four are early and written in Go, and each README lists what is not
there yet. Charthouse's first benchmark found no measurable effect, and its
README says so.

Smaller command-line tools from June 2026:
[fan](https://github.com/ravistakumar/fan) runs independent coding tasks in
parallel, each in its own git worktree;
[cast](https://github.com/ravistakumar/cast) compiles one agent skill for
several coding agents; and [prr](https://github.com/ravistakumar/prr)
sharpens a prompt before an agent runs it.

## How I work

Spec first, tests first. I build with coding agents, and in the four
projects above the commit history says so in its co-author lines. What I
rely on is evidence rather than the agent's word: mutation testing, a crash
suite that kills the process at every named crash point, documentation that
the tests execute, and benchmarks that are published when they show nothing.

## Contact

[LinkedIn](https://www.linkedin.com/in/ravifull/) · [Email](mailto:ravistaprincipal@gmail.com)

The projects here are personal work and are not affiliated with any employer.
