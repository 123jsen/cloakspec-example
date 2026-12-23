# Test Keycloak permissions in GitHub Actions

A directory sync service may read users. It must never delete them. See what happens when a proposed change grants deletion, and what happens when someone removes the test.

**[Use this template](https://github.com/123jsen/cloakspec-example/generate)** to create a practice repository. Open **Actions → Check Keycloak permissions → Run workflow** on your default branch. Select a scenario and open the run summary. GitHub supplies the Linux runner. You need no local installation, credentials or Keycloak server.

| Scenario | Expected result | Inspect |
|---|---|---|
| `current` | Pass on the original files | [Both decisions](candidate.json) |
| `unexpected-grant` | Fail on delete | [One changed decision](scenarios/unexpected.json) |
| `missing-test` | Fail before review | [The shortened suite](scenarios/missing.yaml) |
| `repaired` | Pass with the approved decisions | [The known good input](baseline.json) |

The two failures are intentional. The workflow reads synthetic observations from JSON. The separate realm files below let you have Keycloak evaluate the same policy change.

## Make the change yourself

1. In your copy, change the `delete` decision in `candidate.json` from `deny` to `allow`. Leave `read` alone. Open a pull request.
2. The permission review should report `users / delete` changing from `deny` to `allow`.
3. Delete the corresponding assertion in `suite.yaml` on the same branch. The coverage check should now stop the job. Restore the assertion.
4. Restore the denied decision and keep a description of your experiment in the pull request. In a real application, repair the policy and collect fresh observations.

[Browse the sample pull requests](https://github.com/123jsen/cloakspec-example/pulls?q=is%3Apr). The examples stay on separate branches. A template copy gets the files on the default branch.

## Run locally

[Install CloakSpec v1.0.1](https://github.com/123jsen/cloakspec#install) to match the Action. Run each command from the root of this repository. This template starts with matching decisions, so the first command passes. The second command detects a new grant of delete access in `scenarios/unexpected.json`. The third finds a required test missing from `scenarios/missing.yaml`. Both exit with code 1.

```sh
cloakspec test .
cloakspec review suite.yaml --before baseline.json --after scenarios/unexpected.json
cloakspec coverage scenarios/missing.yaml --rules rules.yaml
```

## Check the actual policy in Keycloak

Follow the [isolated Linux setup](https://123jsen.github.io/cloakspec/keycloak-authorization-services.html#evaluate-the-same-policy-in-keycloak). Use only the reviewed synthetic realm files from the default branch. Keep untrusted imports and production data away from the test daemon.

```sh
cloakspec review suite.yaml --realms --rules rules.yaml \
  --before realms/approved.json --after realms/proposed.json
```

The proposed scope permission uses the readers policy for deletion. Expect exit 1. Change its attachment back to the managers policy or use `realms/approved.json` on both sides to verify exit 0. Application enforcement needs its own HTTP test.

## Adapt the workflow

The [workflow](.github/workflows/permissions.yml) checks out the base and proposed files separately. One [CloakSpec Action](https://github.com/123jsen/cloakspec-action) step downloads the CLI, checks both suites against the approved rules and reviews proposed decisions against the approved suite and baseline.

Commit the approved suite, rules and baseline to your default branch before enabling the check. The workflow reads these files from the base branch of each pull request. Keep the two checkout steps. Replace the final step with the snippet below. If you drop the practice scenarios, remove the `scenario` input from `workflow_dispatch` too.

```yaml
- uses: 123jsen/cloakspec-action@d84a212d558f5ed255d4c5a6e552f6a0b4616b90 # v1.0.1
  with:
    suite: approved/suite.yaml
    rules: approved/rules.yaml
    proposed-suite: proposal/suite.yaml
    baseline: approved/baseline.json
    candidate: proposal/candidate.json
```

Require independent review of the workflow, rules, suite and baseline. The workflow itself is editable in a pull request. Keep permissions read-only and run no code from the proposal.

Replace the example with one service, one allowed operation and one required denial. Keep the observations synthetic. The [CI guide](https://123jsen.github.io/cloakspec/keycloak-ci.html) covers trusted data collection, approvals and exit codes.
