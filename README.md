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

[Install CloakSpec](https://github.com/123jsen/cloakspec#install) and run these commands from this directory. The first command passes on the original files. The other two return exit 1.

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

For your own pull requests, keep the two checkout steps. Use these inputs in place of the exercise selector.

```yaml
- uses: 123jsen/cloakspec-action@d4910ca8fb042e45263e0b8777b243f1992cbbb4 # v1.0.0
  with:
    suite: approved/suite.yaml
    rules: approved/rules.yaml
    proposed-suite: proposal/suite.yaml
    baseline: approved/baseline.json
    candidate: proposal/candidate.json
```

Require independent review of the workflow, rules, suite and baseline. The workflow itself is editable in a pull request. Keep permissions read-only and run no code from the proposal.

Replace the example with one service, one allowed operation and one required denial. Keep the observations synthetic. The [CI guide](https://123jsen.github.io/cloakspec/keycloak-ci.html) covers trusted data collection, approvals and exit codes.
