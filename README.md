# dirtyvanity

I build data systems for a living: SQL Server, C#, PowerShell, and a lot of validation logic. The work only counts if the data comes out right.

My open-source work is a personal effort, done on my own time and equipment. I fix bugs and speed things up, mostly in SQL Server, .NET and PowerShell tooling. Claude AI agents write the fixes under my direction: finding the cause, writing the fix and its tests, and often replying in review. I review the work and I'm accountable for it.

### Merged upstream

What each fix changed, newest first.

<!-- merged-prs:start -->
<a href="https://dirtyvanity-pbc.github.io/oss-contributions/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dirtyvanity-pbc.github.io/oss-contributions/lifecycle-dark.svg">
  <img alt="Where each pull request spent its time over the last 5 days: waiting on maintainers, waiting on us, merged" src="https://dirtyvanity-pbc.github.io/oss-contributions/lifecycle-light.svg" width="720">
</picture></a>

| Pull request | What changed |
|---|---|
| [featrs #473](https://github.com/featrs/featrs/pull/473) | Reject spaced WordRegex tokens when n-grams are joined |
| [featrs #471](https://github.com/featrs/featrs/pull/471) | Reject reordered AutoPipeline input and validate feature_names_out |
| [featrs #466](https://github.com/featrs/featrs/pull/466) | Keep singleton-label rows out of MI neighbour counts |
| [featrs #469](https://github.com/featrs/featrs/pull/469) | Only suggest a scaler that: 1.08 s → 1.31 s |
| [rules_py #1727](https://github.com/aspect-build/rules_py/pull/1727) | Let callers override the default pytest args |
| [bazel-lib #1324](https://github.com/bazel-contrib/bazel-lib/pull/1324) | Print failure_message literally instead of running it as … |
| [toolchains_llvm #973](https://github.com/bazel-contrib/toolchains_llvm/pull/973) | Clang no longer drops the last argument from response files |
| [gitea #40688](https://github.com/go-gitea/gitea/pull/40688) | Label count check 36 s to 0.12 s on PostgreSQL |
| [myPyllant #173](https://github.com/signalkraft/myPyllant/pull/173) | Vaillant holidays and cooling start at the right local time |
| [SqlServerDsc #2501](https://github.com/dsccommunity/SqlServerDsc/pull/2501) | SqlSetup sees Replication on failover clusters |
| [myPyllant #172](https://github.com/signalkraft/myPyllant/pull/172) | Unknown Vaillant system types no longer break loading |
| [SqlServerDsc #2499](https://github.com/dsccommunity/SqlServerDsc/pull/2499) | SqlSetup works when unused Analysis Services is stopped |
| [dbt-sqlserver #940](https://github.com/dbt-msft/dbt-sqlserver/pull/940) | Snapshot delete records get their own unique ID |
| [pylint #11936](https://github.com/pylint-dev/pylint/pull/11936) | Spelling checker about 2× faster, same output |
| [dbatools #10910](https://github.com/dataplat/dbatools/pull/10910) | Unicode job names no longer remove the wrong agent job |
| [dbatools #10913](https://github.com/dataplat/dbatools/pull/10913) | Similar-table search no longer misses Unicode names |
| [bazel-lib #1322](https://github.com/bazel-contrib/bazel-lib/pull/1322) | Source-file updaters work from any directory |
| [Kia UVO #2160](https://github.com/Hyundai-Kia-Connect/kia_uvo/pull/2160) | Energy sensor can show mi/kWh and other units |
| [EF Core Power Tools #3580](https://github.com/ErikEJ/EFCorePowerTools/pull/3580) | Scaffolding keeps pgvector columns from PostgreSQL |
| [EF Core Power Tools #3582](https://github.com/ErikEJ/EFCorePowerTools/pull/3582) | Scaffolding works with SQL Server 2012 and 2014 again |
| [dbatools #10907](https://github.com/dataplat/dbatools/pull/10907) | Writing to temp tables no longer outputs -1 or fails |
| [dbatools #10905](https://github.com/dataplat/dbatools/pull/10905) | Removing agent jobs no longer outputs a stray -1 |
| [Pester #3093](https://github.com/pester/Pester/pull/3093) | Mocks keep nested properties through Select-Object |
<!-- merged-prs:end -->

Every pull request says what part AI played. [How the work is made](https://github.com/dirtyvanity-PBC) · [Every PR, misses included](https://dirtyvanity-pbc.github.io/oss-contributions/) · [All my upstream PRs](https://github.com/search?q=is%3Apr+author%3Adirtyvanity+-user%3Adirtyvanity+-org%3Adirtyvanity-PBC&type=pullrequests)
