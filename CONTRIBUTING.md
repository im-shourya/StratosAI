# Contributing to StratosAI

Thank you for your interest in improving StratosAI! Contributions to the assessment experience, API, machine learning engine, and documentation are welcome.

## Getting started

1. Check the [existing issues](https://github.com/im-shourya/StratosAI/issues) and pull requests before starting work. Discuss substantial changes in an issue first.
2. Fork the repository and clone your fork (replace `YOUR_USERNAME` with your GitHub username).

```bash
git clone https://github.com/YOUR_USERNAME/StratosAI.git
cd StratosAI
git remote add upstream https://github.com/im-shourya/StratosAI.git
git fetch upstream
git switch -c feat/my-change upstream/main
```

3. Follow the [README](README.md#getting-started) for prerequisites and environment configuration. Use local development credentials, never production secrets.

## Project structure

| Directory | Responsibility |
| --- | --- |
| `frontend/` | Next.js and React user interface |
| `backend/` | NestJS API, authentication, persistence and assessment logic |
| `ml/` | Python/FastAPI prediction and optimization services |
| `packages/shared-types/` | Shared TypeScript contracts |

## Local development

Install JavaScript workspace dependencies from the repository root:

```bash
npm ci
```

Configure the environment variables described in the README before starting services. Docker users can follow the README's Compose setup. For manual development, run the following in separate terminals from the repository root:

```bash
npm run dev -w frontend
```

```bash
cd backend
npx prisma generate
npm run start:dev
```

```bash
cd ml
python -m venv .venv
# Activate the virtual environment for your operating system first.
python -m pip install -r requirements.txt
python -m uvicorn app:app --port 5001 --reload
```

## Code quality and testing

Follow the existing TypeScript, Python and formatting conventions. Keep changes focused, update shared contracts when API shapes change, and add tests for new behavior or regressions where practical.

Run the relevant checks from the repository root:

```bash
npm run lint -w frontend
npm run build -w frontend
npm run lint -w backend
npm run test -w backend
npm run build -w backend
```

The backend lint command automatically fixes files; review its changes before committing. Run `npm run test:e2e -w backend` when appropriate with the required local services configured. For ML changes, validate affected endpoints and predictions with representative inputs, and document any changes to datasets, model artifacts or evaluation results.

## Submitting a pull request

- Use a descriptive branch name and Conventional Commits, such as `fix(backend): validate assessment input` or `docs: clarify setup instructions`.
- Keep unrelated changes in separate pull requests.
- Never commit API keys, credentials, `.env` files or private assessment data.
- Push your branch to your fork and open a pull request against upstream `main`.
- Follow the [pull request template](.github/pull_request_template.md), explaining what changed, why, and how it was tested. Include desktop and mobile screenshots for UI changes.
- Use a Conventional Commits PR title, as the repository uses it for release versioning. Respond respectfully to review feedback.

## Reporting issues

For bugs, include reproduction steps, expected and actual behavior, relevant environment details, and sanitized logs if available. For feature requests, explain the problem and proposed improvement. Avoid posting sensitive information publicly; report security concerns privately to the maintainer.

## Community and license

Be respectful, constructive and welcoming to other contributors. Contributions should be compatible with the project's [MIT license](LICENSE).
