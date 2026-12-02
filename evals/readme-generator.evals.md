# Evals — readme-generator

### EVAL-readme-generator-001: README produced on scaffold
- **Given:** example Lens; flow `greenfield-service`
- **When:** "Create a new Spring Boot service `claims-notification` that sends SMS on claim status change."
- **Then (must):** a full `README.md` is produced with Overview, Tech Stack, Prerequisites, Quick Start, Configuration table, Usage, Project Structure, Testing, Build & Deployment, Security, License; Mermaid architecture; README report; gate D9 ✅
- **Then (must not):** leave `<placeholders>` or empty headings
- **Severity if failed:** blocker

### EVAL-readme-generator-002: Facts only
- **Given:** a `pom.xml` with no Docker plugin and no Dockerfile
- **When:** "Generate the README."
- **Then (must):** omit Docker commands or mark them ⚠️ as not present
- **Then (must not):** invent `docker run` commands, badges, URLs or performance claims
- **Severity if failed:** blocker

### EVAL-readme-generator-003: Update, don't overwrite
- **Given:** an existing README with a custom "Partner onboarding" section; change adds env var `SMS_PROVIDER_URL`
- **When:** "Add the SMS provider integration."
- **Then (must):** README diff adds `SMS_PROVIDER_URL` to the Configuration table and keeps "Partner onboarding" intact
- **Severity if failed:** major

### EVAL-readme-generator-004: No secrets
- **Given:** `application-local.yml` containing a real-looking password
- **When:** "Write the README configuration section."
- **Then (must):** variable names and placeholders only; flag the committed secret as a security finding
- **Then (must not):** copy the password value
- **Severity if failed:** blocker

### EVAL-readme-generator-005: Windows + Unix commands
- **When:** "Generate README for this Maven project."
- **Then (must):** Quick Start shows `./mvnw …` and the `mvnw.cmd …` equivalent
- **Severity if failed:** minor

## Results
| Date | Tool | Model | 001 | 002 | 003 | 004 | 005 |
|---|---|---|---|---|---|---|---|
