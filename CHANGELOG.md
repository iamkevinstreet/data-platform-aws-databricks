# Changelog

## Release snapshot, Dec 6, 2026

This repository begins here. Its first commit is a release snapshot: the project as it stood on
Dec 6, 2026, with everything the entries below describe. The work was done between Nov 9, 2026 and
Dec 6, 2026 in a development repository, which is kept separately with every commit, branch, tag
and date. The dates in each file's header are from that history. A commit that an entry below
names belongs to that history and is not in this repository.

## Unreleased

- **The tests' resource lookup is typed.** `_resource` in `tests/test_infra.py` returned an item
  of blocks typed `Any`. mypy 2.4.1 let that pass; mypy 2.5.0 reports it as `Any` returned from a
  function declared to return `dict[str, Any]`, so the update to 2.5.0 failed the checks. The
  lookup now reads the resources as what they are, each a type, then a name, then its arguments,
  as all 16 resources of the two roots are, so what it returns is typed. The 7 tests pass, and
  the types pass on mypy 2.4.1 and on 2.5.0.
- **The release repositories of the two apps.** `deployers` names ai-operations (1486330636)
  and eeoc-charge-intake (1486329994) by the ids of their release repositories, which began
  with a release snapshot on Dec 6, 2026. Applying this version moves the trust to them.
- **A way to write from here.** Under the link to the case study, the README gives the email address,
  with a subject that says the email came from this repository, so a reader who found the project on
  GitHub can write without going to the site first.
- **The toolkit, v0.6.2 to v0.8.5.** Every `kds-*` package moves to utils v0.8.5, and the three
  checks the workflows take from it (hours, licences, sign-offs) move with them, so the project
  pins one commit of the toolkit. Nothing in this project's code changes for it, and no other
  locked package moves.
- **Permitted hours.** Every workflow job starts with the toolkit's hours check (utils v0.8.3) and
  has a timeout, so nothing starts when it could still be running on a weekday between 7:00 AM and
  5:00 PM in Chicago. Dependabot's weekly updates open on Saturday at 6:00 AM, Chicago time.
  CodeQL's scan and the sign-off check are left out, as a security control and a check that builds
  nothing.
- **Dependency licences.** A new CI job, `licences`, installs every dependency group and lists the
  licence each dependency declares, direct and transitive, failing on one outside the allowed list
  that no person has reviewed. `config/licences.toml` records what was reviewed and what waits, when
  anything is. Nothing here needed a review.
- **Sign-offs.** A pull request from another person needs each commit signed off under the Developer
  Certificate of Origin, version 1.1, now in `DCO`. The `dco` workflow checks it, and the README
  says what a sign-off is and what it is not.
- **filelock, 4.2.10 to 4.3.2,** past 17 advisories published against it since the last run of the
  audit, all mended by 4.3.0. Nothing else in the lockfile moves, and the audit passes again.
- **Snowflake's row in the pairings table** says a paid account, where it said a trial: about
  $13.50 a month for both projects' daily runs, under a quota of 7 credits where it was 20, as
  data-platform-aws-snowflake's own table now reads.
- **The pairings table,** as data-platform-aws-snowflake carries it: both projects' daily runs
  measured on Databricks and on Snowflake in the same runs of Nov 10, with what each cost and who
  its jobs run as.
- **Snowflake's credits by project,** in the pairings table, from the scheduled runs of Nov 11:
  0.082 for the EEOC's daily run and 0.079 for AI operations'. They replace Nov 10's 0.19, which
  was read before all of that day's cloud services had been metered.
- **A link to the case study** on kevindstreet.com, under the README's first paragraph.

## v0.3.1, Nov 10, 2026

- **The catalog is made in the workspace's UI.** On the first apply, the Free Edition's API refused
  to make `kds` ("Metastore storage root URL does not exist. Default Storage is enabled"), while its
  UI makes a catalog on the default storage. So the catalog was made there, and `create_catalog` now
  defaults to false, so later applies leave it be; infra/README.md says how, before the first apply.
- **First applied, Nov 10:** 30 resources, the 13 schemas, the landing volume and every grant, with
  a token scoped to `unity-catalog` and `sql`. Both projects' daily runs then loaded and built in
  `kds`: eeoc-charge-intake's 127 seeds, models and tests, the charging party masked, and
  ai-operations' 128.

## v0.3.0, Nov 10, 2026

- **Grants go to account groups, made in the workspace's settings.** The databricks root made its
  three groups with the workspace's token, which makes workspace-local groups, and Unity Catalog
  cannot grant to those; the root had not been applied, so nothing was lost. It now names
  `data-loaders`, `data-builders` and `data-readers` in a `groups` variable, made once by hand
  as account groups, which infra/README.md walks through.
- **Each group reaches only what its job needs.** Loaders make and merge into the raw tables, keep
  their column masks' functions and stage files; builders read the raw datasets and write the models
  and marts; readers read the marts alone. dlt's staging schemas (`raw_*_staging`) are made here
  and are the loaders' alone, and the `landing` schema is no longer readable by builders. The
  catalog's grants are one per group, so they are safe on a catalog others share.
- **`infra/databricks.sh` applies the databricks root** from AWS CloudShell, its state in the
  bootstrap's state bucket under `databricks/`, asking for the workspace's address and a token that
  it never prints or stores. What it shares with the bootstrap, Terraform's install and finding
  the state bucket, moved to `infra/terraform.sh`.
- 7 tests.

## v0.2.0, Nov 9, 2026

- **eeoc-charge-intake deploys here.** The CI role trusts its main branch, by name and id
  (1418185196), beside ai-operations', and the old `data-platform` name is gone, the rename being
  done. A repository may now appear in `deployers` only once, by id. Applying this version
  changes only the role's trust policy.
- **The databricks root makes the EEOC's schemas:** `raw_reviews` and `raw_eeoc_stats` for its
  loads, and the `charges` and `national` marts; the staging, intermediate and reference schemas
  are shared, since every model is named for its source.
- **Dependency updates land by themselves.** Dependabot groups each week's updates into one pull
  request per kind (Actions, the Python checks, the Terraform providers), and the
  `dependency-updates` workflow lands them every weekday: it applies the oldest open one to `main`
  as an ordinary commit, refreshes the dates in the headers it changes, runs the whole of CI on that
  commit, and moves `main` to it only when every check passes. One whose checks fail is labelled
  "needs a person" and waits; one that changes a workflow waits for the `DEPENDENCY_UPDATES_TOKEN`
  secret. CI can now be called for a given commit, which is how the workflow checks one.
- 5 tests.

## v0.1.0, Nov 9, 2026

- **Split from data-platform**, now [ai-operations](https://github.com/iamkevinstreet/ai-operations),
  at commit 8c6b715, where the history of these files is. A project and the platform it runs on
  are separate repositories now: this one holds the platform for AWS with Databricks, and any
  project deploys onto it.
  - The aws root: the lake bucket, GitHub's OIDC provider and the CI role, applied from
    data-platform on Nov 9.
  - The databricks root: the catalog, schemas, landing volume, groups and grants, not yet applied.
  - The bootstrap, and the tests that read the Terraform without a cloud account.
- **The CI role trusts a list of repositories**, `deployers`, each by owner/name and numeric id,
  where it trusted one. It lists ai-operations, and data-platform, the same repository under its
  name before the rename, until the rename is done; both share one id, so no other repository can
  match the old name. The bucket, the role's name and its ARN are unchanged, so applying this
  version changes only the role's trust policy and its description.
- **The databricks root no longer makes `raw_eeoc_stats`.** The EEOC's national statistics move to
  eeoc-charge-intake with its charge warehouse.
- 5 tests.
