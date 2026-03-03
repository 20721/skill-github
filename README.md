# GitHub Skill

Interact with GitHub using the `gh` CLI. Use `gh issue`, `gh pr`, `gh run`, and `gh api` for issues, PRs, CI runs, and advanced queries.

## Features

- **Pull Request Management**: Check CI status, view details, manage reviews
- **Workflow Monitoring**: List recent runs, view logs, debug failures  
- **Issue Tracking**: Create, list, update issues with structured output
- **Advanced Queries**: Use `gh api` for custom data access with JSON filtering
- **Structured Output**: JSON format support with jq filtering for automation

## Usage Examples

### Pull Requests
```bash
# Check CI status on a PR
gh pr checks 55 --repo owner/repo

# View PR details
gh pr view 55 --repo owner/repo

# List recent PRs
gh pr list --repo owner/repo --limit 10
```

### Workflow Runs
```bash
# List recent workflow runs
gh run list --repo owner/repo --limit 10

# View a specific run
gh run view <run-id> --repo owner/repo

# View logs for failed steps only
gh run view <run-id> --repo owner/repo --log-failed
```

### Issues
```bash
# List issues with JSON output
gh issue list --repo owner/repo --json number,title,state

# Filter with jq
gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'
```

### API Queries
```bash
# Get PR with specific fields
gh api repos/owner/repo/pulls/55 --jq '.title, .state, .user.login'

# Custom GraphQL queries
gh api graphql -F owner='owner' -F repo='repo' -f query='
  query($owner: String!, $repo: String!) {
    repository(owner: $owner, name: $repo) {
      issues(first: 10) { nodes { title } }
    }
  }
'
```

## Requirements

- GitHub CLI (`gh`) installed and authenticated
- Repository access permissions configured

## Installation

This skill is automatically available when the `gh` CLI is installed on your system.

## GitHub Repository

https://github.com/20721/skill-github