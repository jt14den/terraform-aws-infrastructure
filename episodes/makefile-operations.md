---
title: "The Makefile: Daily Operations"
teaching: 20
exercises: 10
---

:::::::::::::::::::::::::::::::::::::::::::::::: callout

### Dataverse extension: case study

This is outside the six-episode public core. Operational commands and historical
status descriptions are examples for analysis, not a current production runbook.
No AWS or private access is required to discuss the included material. Only
authorized maintainers using a reviewed, current runbook should operate the
actual service. Do not run these commands as workshop exercises.

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::: questions

- What can I do from the Makefile?
- What does `make rebuild` actually do, step by step?
- When do I run `make baseline` vs. `make reindex`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- List the main Makefile targets and what each does.
- Trace the steps of `make rebuild` in order.
- Interpret an illustrative baseline snapshot without contacting infrastructure.
- Identify when each operational target should be used.

::::::::::::::::::::::::::::::::::::::::::::::::

## Why a Makefile

The `dataverse-infrastructure` Makefile is the daily operations interface for this project.
It wraps Terraform, Ansible, and the baseline scripts behind named targets so you rarely
need to invoke those tools directly.

A Makefile target is a named command. Running `make <target>` executes the commands
associated with that target. For example:

```bash
make rebuild ENV=tim
```

...runs a sequence of Terraform and Ansible commands in the right order, with the right
arguments, for Tim's environment.

The Makefile lives in `dataverse-infrastructure/`. Most targets require an `ENV` argument
that specifies which operator environment to work with.

## Main targets

### `make rebuild`

Destroys and recreates **the entire environment** (EC2, RDS, and S3 together), then
configures it and restores data. It requires `DB_PASS` and prints a real warning before
it runs, because of exactly the misconception this section used to encode: this is not
an EC2-only operation.

The seven steps below were statically checked against the local orchestration Makefile at `9e4d642` on 2026-10-04. This is not evidence of a successful rebuild or the current deployed state. The destroy command is unscoped; actual deletion depends on resource configuration, deletion protection, and provider behavior. The historical target describes:

1. **Destroy**: `terraform destroy` tears down the whole per-environment module: EC2,
   RDS, and the S3 bucket all go together. Nothing about this step is EC2-scoped.
2. **Provision**: `terraform init -upgrade` then `terraform apply` builds all of it
   back from scratch: new EC2 instance, new empty RDS database, new empty S3 bucket.
3. **DNS propagation**: prints the new EC2 IP and pauses for you to manually update
   the DNS A record (this is the Elastic IP gap from [Terraform](terraform-infrastructure.md) in practice: the IP
   really did change, and nothing updates DNS automatically yet).
4. **Ansible**: runs `site.yml` to install and configure Payara, Solr, Apache, and Dataverse.
5. **Restore the database from S3**: `scripts/restore-db.sh` pulls the latest dump and
   loads it into the just-created, currently-empty RDS instance. This step exists
   *because* step 1 wiped the database. Without it, rebuild would hand you an empty Dataverse.
6. **Start Payara**: over SSH (`ssh rocky@$IP 'sudo systemctl start payara'`).
7. **Wait, then reindex**: polls the app until it responds, then runs `make reindex`
   to rebuild Solr from the just-restored database.

There is no test-suite step at the end: rebuild ends at reindex and tells you to
`make logs` to monitor. Running `make test` afterward is a separate, manual step.

![The seven make rebuild steps run in sequence, ending at reindex. make test is a separate step run manually afterward, not part of the rebuild pipeline.](fig/rebuild-steps.svg){alt="Pipeline diagram of the 7 make rebuild steps in order: 1 Destroy (terraform destroy), 2 Provision (terraform apply), 3 DNS propagation (manual A record update), 4 Ansible (site.yml), 5 Restore DB from S3 (restore-db.sh), 6 Start Payara (over SSH), 7 Wait then reindex (make reindex). A dashed line points from step 7 to make test, labeled as a separate, manual step not included in the rebuild pipeline."}

Use `make rebuild` when:

- Starting fresh after a failed or degraded environment
- Testing infrastructure changes that require a clean stack
- Validating a new Ansible configuration from scratch

```bash
make rebuild ENV=tim DB_PASS=<dataverse_postgresql_password>
```

::::::::::::::::::::::::::::::::::::: callout

### A database restore is not complete recovery

The single most consequential fact about `make rebuild`: it destroys RDS and S3 along
with EC2, and the reason the environment isn't empty afterward is step 5, restoring from
a database dump in S3 (`ucla-dataverse-migration-assets`), a *separate* bucket from the
one `terraform destroy` just deleted. The security/reliability audit of this repo calls
this restore-every-rebuild pattern "the single most valuable reliability practice here":
it means every rebuild is implicitly a disaster-recovery drill, exercising a database restore when the target succeeds. It does not prove file/object recovery or full integrity. But it also means a stale or missing dump turns rebuild into "spin up an
empty Dataverse," not "restore my environment." There's no confirmation step that checks
dump freshness before restoring (a known gap, audit F4).

::::::::::::::::::::::::::::::::::::::::::::::::

### `make baseline`

Captures a timestamped JSON snapshot of the current state of the Dataverse instance.
The snapshot includes:

- Dataset count (published, draft, total)
- File count
- User count
- Dataverse collection count
- S3 object count and total bytes

```bash
make baseline ENV=tim
```

The snapshot is saved to `baseline-snapshots/baseline_<timestamp>.json` and optionally
uploaded to S3 if `BASELINE_UPLOAD_BUCKET` is set:

```bash
BASELINE_UPLOAD_BUCKET=ucla-dataverse-migration-assets make baseline ENV=jamie
```

Jamie's production baseline (run before migration begins) is the anchor for the
Phase 7 post-cutover comparison. Upload it to S3 so it is durable and shared.

### `make baseline-compare`

Compares two baseline snapshots and reports differences:

```bash
make baseline-compare BEFORE=baseline-snapshots/before.json AFTER=baseline-snapshots/after.json
```

A passing comparison shows matching counts across all fields, with one deliberate
exception: `downloads`/guestbook-history drift is treated as informational only, not a
failure, since download counts can legitimately keep changing between the two snapshots.
Any discrepancy in dataset or file counts, though, is a problem to investigate before
declaring the migration complete.

### `make reindex`

Triggers a full Solr reindex of all datasets from the database.

```bash
make reindex ENV=tim
```

Run this after:

- Any database restore
- A `make rebuild` that restored from a backup
- Noticing that Dataverse search returns no results or stale results

Reindexing triggers Dataverse to read all dataset metadata from RDS and send it to Solr.
The time it takes depends on how many datasets exist.

Under the hood this is a `curl -X DELETE` to Dataverse's admin API over public HTTPS.
That only works today because that API is currently open to the internet, a Critical
security finding covered in depth in [Dataverse stack](dataverse-stack.md). `make baseline` and `make test` share the
same dependency.

### `make test`

Runs the pytest test suite against the target environment:

```bash
make test ENV=tim
```

The tests cover API smoke tests, S3 connectivity, Solr health, and basic CRUD operations.
See [Testing and validation](testing-validation.md) for detail on what the tests check.

## The `ENV` argument

Most targets require `ENV=<operator>` to specify which environment to use.
Valid values are `tim` and `jamie`. This controls:

- Which Terraform environment directory is used (`environments/tim` or `environments/jamie`)
- Which Ansible inventory file is used
- Which group_vars overrides are applied

Running `make rebuild` without `ENV` will error. Always specify it.

## How the Makefile evolved (Late 2026 guardrails)

To close the operational gaps documented in the historical snapshot above, the
orchestration layer added explicit preflight, binding, and safety gates:

- **Plan binding (`scripts/env-guard.sh`):** Bare `terraform apply` was replaced by
  `make doctor ENV=<env>` → `make plan ENV=<env>` → `make apply ENV=<env> PLAN=.plans/<env>.tfplan`.
  Each saved plan gets a mode-`600` `.meta` sidecar hashing the plan bytes, AWS account ID,
  all three repo `HEAD`/working-tree fingerprints, and `tfvars`/`TF_VAR_*` inputs; `apply`
  refuses to run if anything drifted after review.
- **Opt-in destroy only:** After retiring `tim`, `DISPOSABLE_ENVS` defaults to empty so
  `make destroy` and `make rebuild` refuse every environment unless an operator explicitly
  opts in (`DISPOSABLE_ENVS=staging`).
- **Dump freshness gate (`make check-dump`):** Verifies that the newest S3 backup is fresh
  (`<=26h`) and above minimum size before any restore (closing audit F4), and
  `scripts/restore-db.sh` passes the DB password over SSH stdin rather than process argv.
- **Consolidated post-restore playbook (`make restore-converge`):** Replaces the multi-step
  raw-SSH post-restore sequence (JPA tables → Payara/Flyway start → persistent WAR redeploy
  from `/usr/local/dataverse/dataverse.war` → post-restore DB settings → Solr reindex) with a
  single idempotent Ansible playbook (`dataverse-ansible/restore.yml`).
- **Admin API closed to the internet:** `make reindex` and Ansible now call
  `http://localhost:8080/api/admin/...` over SSH while Apache blocks public `/api/admin`
  (including URL matrix-parameter bypasses like `/api;x/admin`).

::::::::::::::::::::::::::::::::::::: challenge

### Trace a rebuild, for real this time

Use the seven-step excerpt above. Authorized maintainers can also compare it with the current private Makefile without executing it:

1. What happens to the RDS database during step 1? What restores it, and from where?
2. Does the target end with a test run? What does it actually end with?
3. What manual action does step 3 require from the operator, and what does that tell you about the Elastic IP's current state ([Terraform](terraform-infrastructure.md))?

:::::::::::::::::::::::::::::::::::: solution

1. `terraform destroy` in step 1 deletes the RDS instance along with EC2 and S3. The
   whole module goes together. Step 5, `scripts/restore-db.sh`, restores it from a dump
   pulled from the `ucla-dataverse-migration-assets` S3 bucket (a separate bucket from
   the one that just got destroyed).
2. No. It ends with step 7 (wait for the app, then `make reindex`) and a message pointing
   you to `make logs` to monitor. `make test` is a separate command you run yourself afterward.
3. Step 3 pauses and prints the new EC2 IP, asking you to update the DNS A record by hand
   before continuing. That's only necessary because the Elastic IP doesn't yet survive a
   rebuild ([Terraform](terraform-infrastructure.md)). If it did, this manual step wouldn't exist.

::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- The Makefile is the daily operations interface: rarely run Terraform or Ansible directly.
- `make rebuild ENV=<env> DB_PASS=<pass>` destroys and recreates EC2, RDS, **and** S3 together, then restores the database from an S3 dump. It does not preserve data by default: the restore step is what puts data back.
- `make baseline ENV=<env>` captures a timestamped snapshot to `baseline-snapshots/`, with dataset, file, and S3 counts.
- `make reindex ENV=<env>` rebuilds the Solr index after any database restore, and depends on the admin API being open over public HTTPS (a known security gap, [Dataverse stack](dataverse-stack.md)).
- Always specify `ENV=`: the Makefile will error without it.

::::::::::::::::::::::::::::::::::::::::::::::::
