# always-day-1/.github

Organization-wide defaults for `always-day-1`:

| Path | Purpose |
| --- | --- |
| `profile/README.md` | Organization profile |
| `workflow-templates/publish-guard.yml` | "publish-guard" template under *Actions → New workflow*, calling the reusable workflow `always-day-1/publish-guard/.github/workflows/publish-guard-reusable.yml@v1` |
| `.github/workflows/publish-guard.yml` | Gates this repository with the same workflow |

To make the check required on a repository, run `scripts/enable-repo-guard.sh <repo>` from [publish-guard](https://github.com/always-day-1/publish-guard) (required check name: `publish-guard / publish-guard`).
