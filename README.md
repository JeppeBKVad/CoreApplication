# CoreApplication

Proof-of-concept repository for the Microsoft Foundry support agent.

This repository is used to validate that a GitHub App can safely interact with a codebase on behalf of an AI support workflow.

## Purpose

The support agent proof of concept is intended to:

- inspect repository code when support asks product questions
- answer with references to relevant files
- identify likely code bugs from evidence
- create a branch with a proposed fix
- open a pull request for human review

## Current POC status

The GitHub App has been validated for:

- installation lookup
- repository read access
- branch creation
- file updates on a non-default branch

## Local Invocation Test

You can verify the agent endpoint locally by sending a POST request to `/invocations`:

```powershell
$body = @{
  product = "CoreApplication"
  question = "What does this repository do? Answer using README evidence."
  ticket_id = "LOCAL-TEST"
  severity = "low"
  requester = "demo@example.com"
  create_pr_if_bug = $false
} | ConvertTo-Json -Compress

Invoke-RestMethod `
  -Uri "http://localhost:8088/invocations" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

A successful response confirms that the local invocation path is reachable.

## Safety model

The agent should not merge pull requests or push directly to the default branch. Proposed fixes should go through normal pull request review.
