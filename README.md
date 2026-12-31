# Jenkins Shared Library

Reusable Jenkins Shared Library written in Groovy (`vars/`) for standardizing DevSecOps CI/CD pipelines across projects—covering source checkout, SonarQube code quality checks, OWASP dependency scanning, Trivy vulnerability scanning, and Docker image build/push/compose workflows.

## Included Pipeline Modules (`vars/`)

| Module | Purpose |
| --- | --- |
| `code_checkout.groovy` | Checks out source code from Git repositories |
| `sonarqube_analysis.groovy` | Runs SonarQube static code analysis |
| `sonarqube_code_quality.groovy` | Enforces SonarQube Quality Gate checks |
| `owasp_dependency.groovy` | Runs OWASP Dependency-Check vulnerability scanning |
| `trivy_scan.groovy` | Scans filesystem/container images with Trivy |
| `docker_build.groovy` | Builds Docker images for the pipeline |
| `docker_push.groovy` | Pushes built images to a container registry |
| `docker_compose.groovy` | Deploys/runs services using Docker Compose |
| `docker_cleanup.groovy` | Cleans up unused Docker images and containers |

---

## How to Configure in Jenkins

1. Open your Jenkins dashboard and navigate to **Manage Jenkins → System**.
2. Scroll to **Global Trusted Pipeline Libraries** and add a new library:

<img src="https://github.com/tagging-danger/jenkins-shared-lib/blob/main/assests/Sharedlib-config-1.png" alt="Jenkins Global Trusted Pipeline Libraries configuration" />

- **Name:** `Shared`
- **Default version:** `main`
- **Project repository:** `https://github.com/tagging-danger/jenkins-shared-lib.git`

<img src="https://github.com/tagging-danger/jenkins-shared-lib/blob/main/assests/Sharedlib-config-2.png" alt="Jenkins Shared Library repository setup" />

---

## How to Use in a Declarative Pipeline

Import the shared library at the top of your `Jenkinsfile`:

```groovy
@Library('Shared') _
```

<img src="https://github.com/tagging-danger/jenkins-shared-lib/blob/main/assests/shared-lib-in-pipeline.png" alt="Using Shared Library in Jenkinsfile" />
