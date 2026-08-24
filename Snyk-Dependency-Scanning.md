# Snyk dependency scanning

## Setup evidence

- Setup date: 11 August 2026
- Tracking issue: [#21](https://github.com/se310-fairshare/fairshare/issues/21)
- Monitored target: `se310-fairshare/fairshare`
- Snyk project dashboard: <https://app.snyk.io/org/yd35/projects> (sign-in required)
- Integration type: GitHub read-only project
- Test frequency: daily automated retesting
- Notification method: Snyk issue-alert email for newly detected or newly disclosed
  vulnerabilities

The read-only integration was selected because FairShare is a public repository and issue #21
requires continuous monitoring and notification, but does not require Snyk to write to the
repository. This follows least privilege: no Snyk API token, GitHub personal access token, or
other credential is stored in the repository or GitHub Actions.

Pull-requests are automatically checked once created. Every new push to the pull-request restarts the check again.
Vulnerabilities found in an pull-request need to be direclty resolved by the assignee.
Dependency remediations are instead tracked through team-approved GitHub issues and
ordinary reviewed pull requests.

## Initial scan

| Manifest | Package manager | Result |
| --- | --- | --- |
| `backend/pom.xml` | Maven | 8 transitive findings: 4 high, 4 medium |
| `frontend/package.json` | npm | 0 findings |

The Maven dependency tree confirmed that all eight backend findings are introduced through
`org.springframework.boot:spring-boot-starter-webmvc:4.1.0` and are controlled by Spring Boot's
dependency-management properties.

## Remediation backlog

| Severity | Dependency | Vulnerability | Tracking issue |
| --- | --- | --- | --- |
| High | `tomcat-embed-core:11.0.22` | CVE-2026-55955 | [#30](https://github.com/se310-fairshare/fairshare/issues/30) |
| High | `tomcat-embed-core:11.0.22` | CVE-2026-53434 | [#30](https://github.com/se310-fairshare/fairshare/issues/30) |
| Medium | `tomcat-embed-core:11.0.22` | CVE-2026-53404 | [#30](https://github.com/se310-fairshare/fairshare/issues/30) |
| Medium | `tomcat-embed-core:11.0.22` | CVE-2026-55276 | [#30](https://github.com/se310-fairshare/fairshare/issues/30) |
| Medium | `tomcat-embed-core:11.0.22` | CVE-2026-55956 | [#30](https://github.com/se310-fairshare/fairshare/issues/30) |
| High | `jackson-databind:3.1.4` | CVE-2026-59889 | [#31](https://github.com/se310-fairshare/fairshare/issues/31) |
| High | `logback-core:1.5.34` | CVE-2026-13006 | [#32](https://github.com/se310-fairshare/fairshare/issues/32) |
| Medium | `log4j-api:2.25.4` | CVE-2026-49844 | [#33](https://github.com/se310-fairshare/fairshare/issues/33) |

The findings are grouped by atomic dependency upgrade. For example, the five Tomcat findings
share one aligned Tomcat version property and therefore one remediation issue. Each remediation
issue is unassigned in the A1 backlog and must receive team approval before implementation.

## Verification procedure

1. Open the Snyk project dashboard and confirm both manifests are active.
2. Confirm that the frontend project reports no current dependency findings.
3. Compare backend findings with the remediation table above.
4. After an approved remediation reaches `main`, wait for the next daily test or manually
   retest the project and record the updated result on its tracking issue.
5. Do not ignore a finding without a documented team decision.

## References

- [Snyk GitHub read-only projects](https://docs.snyk.io/developer-tools/scm-integrations/organization-level-integrations/github-read-only-projects)
- [Snyk notifications](https://docs.snyk.io/snyk-platform-administration/manage-notifications)
- [Apache Tomcat 11 security](https://tomcat.apache.org/security-11.html)
- [Jackson 3.1 releases](https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1)
- [Logback releases](https://logback.qos.ch/news.html)
- [Apache Log4j security](https://logging.apache.org/security.html)

Generative AI assisted with organizing and auditing the setup evidence. The imported manifests,
scan counts, Maven dependency paths, project configuration, and remediation versions were
manually reviewed and verified.
