# `main` branch protection

## Activation evidence

The owner confirmed activation for the final Spec #1 baseline. On 2026-11-17 UTC, `GET /repos/magomez36/cafeteria_Arquitectura-de-Software/branches/main` independently returned:

- `protected: true` and `protection.enabled: true`;
- `required_status_checks.enforcement_level: everyone`;
- the six required checks below.

| Exact required context        | GitHub app ID | Relationship to CI                             |
| ----------------------------- | ------------- | ---------------------------------------------- |
| `quality`                     | 15368         | Includes the blocking Sonar scan/Quality Gate. |
| `CodeQL`                      | 57789         | Native CodeQL analysis check.                  |
| `security / dependency-audit` | 15368         | High/critical dependency findings block.       |
| `security / secret-scan`      | 15368         | Secret findings block.                         |
| `images`                      | 15368         | Builds and Trivy scans API/worker images.      |
| `pr-report`                   | 15368         | Propagates failed or cancelled jobs.           |

The active rule selects the native **`CodeQL`** check. The preview helper now requires that check and the workflow job `security / codeql`. Sonar failure propagates through the required `quality` job. The native `SonarCloud Code Analysis` context is separate from the six required checks.

These checks passed on `341cc4a` ([run 44004176940](https://github.com/magomez36/cafeteria_Arquitectura-de-Software/actions/runs/44004176940)). They must pass again on the documentation commit. PR #1 remains Draft and has no human approval recorded in the reviewed evidence.

On 2026-11-29 UTC, the authenticated branch protection API confirmed one required approval, dismissal of stale reviews, resolved conversations, strict status checks, linear history, and enforcement for administrators. Force pushes and deletions are disabled. The PR bypass list is empty. GitHub reported `REVIEW_REQUIRED` for PR #1.

The dependency audit passed locally with Node 24.22.3 and pnpm 10.12.4 and in [run 44234550006, attempt 2](https://github.com/magomez36/cafeteria_Arquitectura-de-Software/actions/runs/44234550006/attempts/2). GitHub withdrew [GHSA-fc5q-39xc-vjpf](https://github.com/advisories/GHSA-fc5q-39xc-vjpf) on 2026-11-18. Both runs used the existing lockfile and blocking audit level.

Gitleaks scans the full history reachable from the PR merge commit for the required `security / secret-scan` check. Once the repository audit workflow is on `main`, it scans all fetched branches and tags from trusted `main`, on schedule, manually, and after same-repository PR CI. Both scans fail on findings. The original all-refs scan in attempt 2 found nine matches in three test files reachable only from `feature/spec-2`. The same Gitleaks version returned zero findings for the history entering PR #1.

## Required policy and remaining verification

The administrator should verify the active rule includes:

- Pull request required, at least one approving review; dismiss stale approvals and require approval of the latest reviewable push where available.
- All conversations resolved, all six exact required checks successful and the branch up to date.
- Linear history and the agreed rebase integration method.
- No direct-push/bypass exception for normal contributors; force pushes and deletion blocked.

The authenticated settings confirm the configured protection. Run [44230304773](https://github.com/magomez36/cafeteria_Arquitectura-de-Software/actions/runs/44230304773) propagated a calculated Sonar failure to required `quality` under the active rule. The audit also failed in that run. T031 still needs an isolated enforcement case. T034's remaining negative scenarios are open.

Enforcement experiments need a separate authorized disposable PR. Do not attempt a direct push, forced merge or destructive test against `main` or PR #1 merely to collect evidence. No such experiment was run during documentation closure.

## Preparing the baseline review

Once all six required checks pass on the candidate SHA, the owner can move PR #1 out of Draft for a colleague's review. Merge requires that approval, resolved conversations and the current base, using rebase to preserve linear history. After integration, the owners of `feature/spec-2` and `feature/spec-3` can sync their module commits with the accepted `main` baseline before requesting their own reviews.
