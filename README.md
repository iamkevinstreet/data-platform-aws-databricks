# Data platform: AWS with Databricks

[![ci](https://github.com/iamkevinstreet/data-platform-aws-databricks/actions/workflows/ci.yml/badge.svg)](https://github.com/iamkevinstreet/data-platform-aws-databricks/actions/workflows/ci.yml)
[![codeql](https://github.com/iamkevinstreet/data-platform-aws-databricks/actions/workflows/codeql.yml/badge.svg)](https://github.com/iamkevinstreet/data-platform-aws-databricks/actions/workflows/codeql.yml)

Where projects run on AWS with Databricks. Every project follows the same blueprint, and this is
its bottom layer: the place its data lands and its warehouse runs. This repository provisions it,
in Terraform: a private S3 lake bucket, the role a project's GitHub workflows assume to write to
it, with no stored keys, and the Unity Catalog setup a project's loads and models run in. It is
the first of six platform repositories, one for each pairing of AWS, Azure or Google Cloud with
Databricks or Snowflake.

Case study: <https://kevindstreet.com/projects/data-platforms-databricks-snowflake/>

Interested in how this was developed or tested? Or just interested in talking? Email [info@kevindstreet.com](mailto:info@kevindstreet.com?subject=From%20GitHub%3A%20data-platform-aws-databricks). One or two sentences is enough to start.

This repository begins with a release snapshot of the project, made on Dec 6, 2026. The work
behind it is older, and [CHANGELOG.md](CHANGELOG.md) says where its history is kept.

## Status

| Part | State |
| --- | --- |
| The aws root: the lake bucket and the CI role | Applied on Nov 9, 2026, from data-platform, where it was built; moved here unchanged but for the role's trust, which lists the deploying repositories. v0.2.0 added eeoc-charge-intake to them, applied on Nov 10 |
| The databricks root: catalog, schemas, volume, grants | Applied on Nov 10, 2026: the `kds` catalog, made in the workspace's UI since the Free Edition's API cannot make one on its default storage, then 13 schemas, the landing volume and each account group's grants. Both projects have loaded and built there since, with the charging party's name masked |
| Deploying here | [ai-operations](https://github.com/iamkevinstreet/ai-operations) and [eeoc-charge-intake](https://github.com/iamkevinstreet/eeoc-charge-intake): every day each loads and builds on Databricks, and copies its warehouse and docs to the lake under its own prefix |

The Databricks Free Edition runs in Databricks' own hosting, not in this AWS account. A Databricks
workspace inside this account, reading the lake through Unity Catalog, needs a Databricks trial;
that is the next step for this pairing.

## What it provides

| Piece | What it is | Where |
| --- | --- | --- |
| Lake bucket | Private, encrypted, versioned, TLS only; replaced versions expire after 30 days | [infra/aws/main.tf](infra/aws/main.tf) |
| CI role, `data-platform-ci` | Assumed through GitHub's OIDC token by the main branch of each listed repository, for an hour at most; lists, reads and adds objects, never deletes | [infra/aws/main.tf](infra/aws/main.tf) |
| Deployers | The repositories the role trusts, each by owner/name and numeric id | [infra/aws/variables.tf](infra/aws/variables.tf) |
| Unity Catalog setup | A catalog, a schema per layer and per load's staging, a landing volume, and what each of three groups may do: load, build or read | [infra/databricks/main.tf](infra/databricks/main.tf) |
| Bootstrap | Builds or changes the aws root from AWS CloudShell, with its state in a private bucket | [infra/bootstrap.sh](infra/bootstrap.sh) |
| Databricks apply | Applies the databricks root from AWS CloudShell, its state beside the aws root's, with a workspace token typed in and never stored | [infra/databricks.sh](infra/databricks.sh) |

## How a project deploys here

1. Add its repository to `deployers` in [infra/aws/variables.tf](infra/aws/variables.tf), by
   owner/name and numeric id (`gh api repos/OWNER/NAME --jq .id`), and apply the aws root again.
2. In that repository's Actions settings, set the secrets `AWS_ROLE_ARN` and `LAKE_BUCKET` (the
   bootstrap prints both) and the variable `AWS_REGION`; for Databricks, the secrets
   `DATABRICKS_HOST`, `DATABRICKS_HTTP_PATH` and `DATABRICKS_TOKEN` and the variable
   `DATABRICKS_CATALOG`.
3. Write under the project's own prefix in the lake, `s3://LAKE_BUCKET/PROJECT/`.

Anything that names the account is a secret, not a variable, because a public repository's logs
are public.

## Set up or change it

From AWS CloudShell, as [infra/README.md](infra/README.md) describes: clone this repository and run
the bootstrap with the lake bucket's name. Terraform shows its plan and waits for a yes; read the
plan before answering, as it should change only what was edited.

## The pairings

The same projects, deployed on each pairing and measured the same way. This repository's row is
in bold.

| Pairing | Setup | The EEOC's daily run | AI operations' daily run | Cost | Who the jobs run as |
| --- | --- | --- | --- | --- | --- |
| **AWS with Databricks (Free Edition)** | **Terraform from CloudShell with a workspace token; account groups made by hand** | **Loads in 55 s and 17 s, then all 127 seeds, models and tests in 70 s** | **Load in 58 s, then all 128 in 68 s** | **Nothing** | **One person's token, the owner of what it makes; a column mask hides names from everyone** |
| [AWS with Snowflake](https://github.com/iamkevinstreet/data-platform-aws-snowflake) (Enterprise, on demand) | Terraform from CloudShell with a key that never leaves it | Loads in 32 s and 22 s, then all 127 seeds, models and tests in 30 s | Load in 34 s, then all 128 in 32 s | About $13.50 a month for both: 0.082 credits for the EEOC's daily run and 0.079 for AI operations' on Nov 11, at $3.00 a credit, under a 7-credit monthly quota | A service user per job, by GitHub's OIDC token; a masking policy hides names from every role |

Measured in the same daily runs on Nov 10, on the same commits: eeoc-charge-intake's
[42887179186](https://github.com/iamkevinstreet/eeoc-charge-intake/actions/runs/42887179186) and
ai-operations' [42887184672](https://github.com/iamkevinstreet/ai-operations/actions/runs/42887184672).
A load runs from its command's start to dlt's report that it finished, the EEOC's review exports
first, then the EEOC's national table; a build is dbt's own clock. Snowflake's credits are from the
scheduled runs of Nov 11, which fell in different hours, so each project's show on their own; that
platform's [README](https://github.com/iamkevinstreet/data-platform-aws-snowflake#costs) has them
by warehouse.

## Costs

The bucket holds a few megabytes, which cost cents a month; the role and GitHub's OIDC provider
cost nothing, and so does the Databricks Free Edition. Nothing here runs between deployments.

## Layout

```text
infra/aws/          the lake bucket, GitHub's OIDC provider and the CI role
infra/databricks/   the Unity Catalog objects and their grants
infra/bootstrap.sh  the aws root's first apply, and every later one, from AWS CloudShell
infra/databricks.sh the databricks root's apply, from AWS CloudShell
infra/terraform.sh  what both scripts share: Terraform's install and the state bucket
tests/              the Terraform read without a cloud account
```

## Permitted hours

Development, builds, tests, licence scans, deployments and data refreshes run only outside weekdays
7:00 AM to 5:00 PM in Chicago (America/Chicago, daylight saving included). Every job in this
repository's workflows starts with the permitted-hours check from
[utils](https://github.com/iamkevinstreet/utils#permitted-hours), which refuses a job that could
still be running when those hours begin, with 15 minutes kept in reserve. Dependabot opens its
weekly updates on Saturday at 6:00 AM, and the workflow that lands them runs at 09:17 UTC on
weekdays, 3:17 or 4:17 AM in Chicago.

What this does not control: GitHub may start a scheduled workflow late, which the check allows for;
Dependabot opens a security update when an advisory appears, at any hour; CodeQL's scan is a
security control and is left out; and nothing on GitHub stops a push.

## Testing

```bash
make install   # the checks' environment, from uv.lock
make check     # lint, format, strict types and the code standard
make test      # 7 tests: the Terraform parsed and its rules checked
```

CI also runs `terraform fmt` and `terraform validate` on both roots.

## Dependency licences

The `licences` job in CI installs every dependency group and lists the licence each dependency
declares, direct and transitive, from the installed packages. It fails on a licence outside the
allowed list that no person has reviewed. A package off the list would be recorded in
`config/licences.toml`, as kept by a person's decision or as waiting for one; nothing here is, so
there is no such file yet.

On Dec 6, 2026 it listed 61 Python packages, and none needed a review.

It reads what packages declare, not licence texts; it does not list system libraries, GitHub Actions
or what a hosted runner brings; and a pass means nothing new needs a look, not that anything is
owned or cleared.

## Contributing

Changes come in as pull requests. Every commit in one must be signed off under the [Developer
Certificate of Origin](DCO), version 1.1: its message ends with a line `Signed-off-by: Your Name
<you@example.com>` that names the commit's author, which `git commit --signoff` adds. The `dco`
workflow checks each pull request from another person.

A sign-off is your own statement that you wrote the contribution, or otherwise have the right to
submit it, under this repository's licence, Apache-2.0. It does not transfer ownership: you keep the
copyright in what you wrote. Neither the line nor the check proves the statement true or the title
to the work clean. Commits made before this policy carry no sign-off, and none is added after the
fact.

A pull request's checks do not start on a weekday between 7:00 AM and 5:00 PM in Chicago; they run
when it is pushed to, or run again, outside those hours.

## Changelog and license

[CHANGELOG.md](CHANGELOG.md) lists every change, and [SECURITY.md](SECURITY.md) how to report a
vulnerability. Licensed under the [Apache License 2.0](LICENSE).
