# Snyk dependency scanning

## Current setup

- Setup date: 24 August 2026
- Tracking issues: [#21](https://github.com/se310-fairshare/fairshare/issues/21) and [#62](https://github.com/se310-fairshare/fairshare/issues/62)
- Monitored target: `se310-fairshare/fairshare`
- Integration type: GitHub Cloud App
- Monitored manifests: `backend/pom.xml` and `frontend/package.json`
- Test frequency: daily automated retesting
- Automatic Fix PRs: enabled for new vulnerabilities and known vulnerabilities (backlog)
- Fix PR strategy: one PR per vulnerability
- Pull request checks: enabled for Snyk Open Source security and licenses

The GitHub Cloud App can create remediation pull requests without storing a Snyk token,
GitHub personal access token or other credential in the repository. The option to fix all
vulnerabilities for the same dependency in one pull request is disabled.

## Current scan

| Manifest | Package manager | Dependencies | Result |
| --- | --- | ---: | --- |
| `backend/pom.xml` | Maven | 88 | 0 issues |
| `frontend/package.json` | npm | 7 | 0 issues |

Both projects were imported and tested successfully on 24 August 2026. Snyk did not create a
Fix PR because neither project currently has a vulnerability. If a compatible fix becomes
available for a new or known vulnerability, Snyk is configured to create a separate Fix PR.
Each Fix PR must still pass the normal test and review workflow before it is merged.

## Setup evidence

The import log confirms that Snyk created projects for both manifests.

![Snyk GitHub Cloud App import log](images/snyk-github-cloud-app-import.png)

The backend project was tested through the GitHub Cloud App and reports no issues.

![Snyk backend scan with no issues](images/snyk-backend-scan.png)

The frontend project was tested through the GitHub Cloud App and reports no issues.

![Snyk frontend scan with no issues](images/snyk-frontend-scan.png)

## Previous scan and remediation

The original read-only setup under issue [#21](https://github.com/se310-fairshare/fairshare/issues/21)
found eight transitive backend vulnerabilities and no frontend vulnerabilities. The backend
findings were tracked through issues [#30](https://github.com/se310-fairshare/fairshare/issues/30),
[#31](https://github.com/se310-fairshare/fairshare/issues/31),
[#32](https://github.com/se310-fairshare/fairshare/issues/32) and
[#33](https://github.com/se310-fairshare/fairshare/issues/33). The current scan reports zero
issues for both manifests.

Issue [#62](https://github.com/se310-fairshare/fairshare/issues/62) replaced the read-only setup
with the GitHub Cloud App so Snyk can create the automatic remediation pull requests required by
the assignment.

## Verification procedure

1. Open the [Snyk project dashboard](https://app.snyk.io/org/yd35/projects) and confirm both manifests are active.
2. Confirm each project shows `Open on GitHub Cloud App` and has a recent successful snapshot.
3. Confirm automatic Fix PRs are enabled for new vulnerabilities and known vulnerabilities.
4. Confirm `Fix all vulnerabilities for the same dependency in a single PR` remains disabled.
5. Review and test any Snyk Fix PR before merging it.

## References

- [Snyk GitHub Cloud App](https://docs.snyk.io/developer-tools/scm-integrations/organization-level-integrations/github-cloud-app)
- [Automatic Fix PRs for new vulnerabilities](https://docs.snyk.io/scan-with-snyk/pull-requests/snyk-pull-or-merge-requests/create-automatic-prs-for-new-fixes-fix-prs)
- [Automatic Fix PRs for known vulnerabilities](https://docs.snyk.io/scan-with-snyk/pull-requests/snyk-pull-or-merge-requests/create-automatic-prs-for-backlog-issues-and-known-vulnerabilities-backlog-prs)

Generative AI assisted with editing this page. The Snyk configuration, imported manifests and
scan results were manually reviewed and verified.
