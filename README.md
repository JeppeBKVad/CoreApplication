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

```bash
curl -X POST http://localhost:7071/invocations \
  -H "Content-Type: application/json" \
  -d '{"input":"ping"}'
```

Adjust the host and port to match your local runtime. A successful response confirms that the local invocation path is reachable.

## Safety model

The agent should not merge pull requests or push directly to the default branch. Proposed fixes should go through normal pull request review.
