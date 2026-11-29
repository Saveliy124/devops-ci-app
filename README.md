# devops-ci-app

Учебное приложение Flask для ПР № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

- GitHub Actions: `.github/workflows/ci.yml`
- Образ ARM64: `ghcr.io/saveliy124/devops-ci-app`
- Проверка: `/health`
- SHA и latest публикуются после push в main. У PR публикации нет.
