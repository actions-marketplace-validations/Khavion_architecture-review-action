# Khavion Architecture Review

A GitHub Action that reviews the infrastructure-as-code changes in a pull request (Terraform, CloudFormation, Kubernetes) and posts one comment with the findings. Every finding carries a verbatim quote from the cloud provider's own documentation and a link to the page.

The Action calls no AI model. Findings come from a fixed, version-controlled rule set, so the same files always give the same comment. It is a single bundled file: the repository needs no install step.

## Use

```yaml
name: Architecture review
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: Khavion/architecture-review-action@v1
        with:
          key: ${{ secrets.KHAVION_API_KEY }}
          fail-on: high
```

On a pull request the Action lists the changed files through the GitHub REST API, reads the infrastructure files at the head commit, reviews them, and posts or updates one comment. The comment carries a hidden marker, so each push edits the same comment instead of adding another. No checkout step is needed.

On other events (a push, a manual run) the Action reviews the files under `path` on the runner and writes the result to the job summary. Add `actions/checkout` before it in that case.

Pull requests from forks get a read-only token from GitHub, so the comment cannot be posted there. The review still runs and appears in the job summary.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `path` | `.` | Folder or file to review. On a pull request, only changed files under this path are read. |
| `key` | none | Khavion API key. Store it as a secret. Without a valid key the comment shows the top 3 findings. |
| `fail-on` | `none` | `none`, `high`, or `critical`. Fails the job when a finding at that level or worse exists. Counts include findings the free comment does not show, so the gate works without a key. |
| `github-token` | `${{ github.token }}` | Used only to call the GitHub API to read the pull request files and post the comment. |

## Outputs

| Output | Meaning |
| --- | --- |
| `findings` | Number of findings. |
| `score` | Posture score from 0 to 100. |
| `report-url` | Link to the full report. Set only when a valid key is supplied. |

## Free and keyed comments

Without a key the comment shows the top 3 findings by severity, each with its citation, plus counts for the rest, and says:

> Free work-email key opens every finding, the quote total, the recommended next step, and a report link: https://khavion.com/tools/api-key

With a valid key the comment lists every finding, an itemized quote total, the recommended next step, and a link to the report on khavion.com. Every price line ends with "Estimate, not an offer; final pricing by signed statement of work."

If the key cannot be checked, the comment falls back to the free output and says why in one sentence.

## Privacy

The review runs on the GitHub runner. File contents, service lists, and tokens are never sent to anyone. With a key, the Action makes two calls to khavion.com and nothing else: `POST /api/api-key/verify` with the key, and `POST /api/api-key/report` with the key, the rule ids of the findings, and one number: how many services were found.

The Action does not use personal data for advertising or marketing, in line with the GitHub Marketplace Developer Agreement. It collects no analytics and sets no cookies.

## Citations and license

The Action code is MIT licensed (see `LICENSE`).

The quotes in the knowledge base are short passages (25 words or fewer) from the cloud providers' public documentation. They are shown unchanged, with the page they came from, for commentary and attribution. The MIT license covers the code, not those passages: each remains the work of its owner.

## About

Built and maintained by Khavion LLC, an independent firm that reviews cloud partner program filings and advises on GenAI projects. Khavion is not affiliated with, endorsed by, or sponsored by Amazon Web Services, Microsoft, or Google. Their names appear only to say which documentation a quote comes from. Questions: hello@khavion.com.
