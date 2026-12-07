# dirtyvanity

I build data systems for a living: SQL Server, C#, PowerShell, and a lot of validation logic. The work only counts if the data comes out right.

Most of my side projects are private tools for my own home and gear. The public part runs through [dirtyvanity PBC](https://github.com/dirtyvanity-PBC). It makes small, tested fixes to open-source projects, built with Claude agents and reviewed before they open. [How the work is made →](https://github.com/dirtyvanity-PBC)

### Merged open-source contributions

Fixes I've contributed upstream, newest first. [All my upstream PRs →](https://github.com/search?q=is%3Apr+author%3Adirtyvanity+-user%3Adirtyvanity+-org%3Adirtyvanity-PBC&type=pullrequests)

<!-- merged-prs:start -->
| Merged | Project | Pull request | What it fixes |
|---|---|---|---|
| 2026-12-07 | dbatools | [#10910](https://github.com/dataplat/dbatools/pull/10910) | `Remove-DbaAgentJob` can remove a job whose name has Unicode characters, and no longer drops a different job whose name differs only by an apostrophe. |
| 2026-12-07 | dbatools | [#10913](https://github.com/dataplat/dbatools/pull/10913) | `Find-DbaSimilarTable` finds the right table when `-SchemaName` or `-TableName` has Unicode characters. |
| 2026-12-07 | bazel-lib | [#1322](https://github.com/bazel-contrib/bazel-lib/pull/1322) | `write_source_file` updaters work under `rules_multirun` and `bazel run --run_in_cwd`, instead of failing with "File exists". |
| 2026-12-06 | Kia UVO / Hyundai Bluelink (Home Assistant) | [#2160](https://github.com/Hyundai-Kia-Connect/kia_uvo/pull/2160) | The 30-day energy consumption sensor can now be shown in mi/kWh, km/kWh or kWh/100km. |
| 2026-12-06 | EF Core Power Tools | [#3580](https://github.com/ErikEJ/EFCorePowerTools/pull/3580) | Reverse engineering a PostgreSQL database can now map pgvector `vector` columns, with a new opt-in option. |
| 2026-12-06 | EF Core Power Tools | [#3582](https://github.com/ErikEJ/EFCorePowerTools/pull/3582) | Reverse engineering SQL Server 2012 and 2014 databases no longer fails with "Invalid column name 'temporal_type'". |
| 2026-12-06 | dbatools | [#10907](https://github.com/dataplat/dbatools/pull/10907) | `Write-DbaDbTableData` no longer prints a stray `-1` or fails at the end after writing to a temp table. |
| 2026-12-06 | dbatools | [#10905](https://github.com/dataplat/dbatools/pull/10905) | `Remove-DbaAgentJob` no longer prints a stray `-1` next to each removed job. |
| 2026-12-02 | Pester | [#3093](https://github.com/pester/Pester/pull/3093) | `New-MockObject` properties now survive being expanded through `Select-Object`. |
<!-- merged-prs:end -->
