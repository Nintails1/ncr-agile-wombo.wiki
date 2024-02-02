# REPO CI/CD
We've added a series of DevOps features to keep the repository consistent and bug-free:
## CI/CD
### Unified Workflow
We have a [unified workflow](https://github.com/Nintails-TF/ncr-agile-wombo/blob/dev/.github/workflows/workflows.yaml) that:
* Install dependencies
* Runs tests
* Checks branch name conventions
### Milestone Checker
The [milestone file](https://github.com/Nintails-TF/ncr-agile-wombo/blob/dev/.github/workflows/PR-milestone-checker.yaml) checks if every PR has a milestone associated with it.
### Label Checker
The [label checker](https://github.com/Nintails-TF/ncr-agile-wombo/tree/dev/.github/workflows) checks if each PR has a label.
### Issue Checker
The [issue checker](https://github.com/Nintails-TF/ncr-agile-wombo/tree/dev/.github/ARCHIVE) makes sure each PR has an issue number from our sprint backlog.
## TEMPLATES
We've templated interactions to standardise them.
* [Issue Template](https://github.com/Nintails-TF/ncr-agile-wombo/blob/dev/.github/ISSUE_TEMPLATE/issue-template.md)
* [PR Template](https://github.com/Nintails-TF/ncr-agile-wombo/blob/dev/.github/ISSUE_TEMPLATE/pull-request-template.md)
* [User-story Template](https://github.com/Nintails-TF/ncr-agile-wombo/blob/dev/.github/ISSUE_TEMPLATE/user-story-template.md)
# LOCAL CI/CD
The repo also has a series of local features to make sure there are fewer remote conflicts.
## Testing
We use both [Jestjs](https://jestjs.io/) and [supertest](https://www.npmjs.com/package/supertest) to test our back-end microservice.
`npm run test`
## Linting
Each microservice has [eslint](https://eslint.org/) in order to standardise code conventions and techniques.
`npm run lint`
## Hooks
We use [Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) to run tests and linter locally on every code push.
We also check if commit messages follow [conventions](https://www.conventionalcommits.org/en/v1.0.0/) by using [husky](https://typicode.github.io/husky/) to check each commit.
This can be disabled with `SKIP_HOOKS=true git push`
