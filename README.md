# LogLathe

> 🪵 Turning error logs into actionable, plain-language insights.

## Status

🚧 **Early proposal.** Exploring the problem, potential solutions, and technical approach. Implementation details are still open.

## Background

This project is inspired by my experience maintaining Rails and NestJS services running on VMs and Docker.

When something goes wrong in production, identifying the problem is only part of the challenge. Understanding its impact and communicating it to the right people can be just as difficult.

## Problem

There are three parts of incident management that I find particularly inefficient:

- **Detection**: Errors and warnings are written to log files, but without active monitoring, problems may only become visible after users report them.
- **Investigation**: Understanding an error often requires manually tracing logs and reading the source code. This takes time and depends heavily on engineers' familiarity with the codebase.
- **Communication**: Support teams, PMs, and operations often don't know which features or users are affected until engineers have completed their investigation.

As a result, the time between an error occurring and the team understanding its impact can be unnecessarily long.

## Proposed Solution

LogLathe aims to streamline incident response by combining automated log monitoring, AI-assisted code analysis, and plain-language incident reporting.

The idea is to:

1. **Detect** new errors and unusual log events from existing application logs.
2. **Investigate** relevant errors by examining the application logs and the source code of the version currently deployed.
3. **Explain** potential causes, user impact, and suggested next steps in plain language.
4. **Communicate** findings through Slack, making incident information accessible to both technical and non-technical team members.

The goal is to help teams identify problems, understand their impact, and coordinate incident responses more efficiently.

## Design Considerations

Some initial constraints and directions:

- **Minimal application changes**: Work with existing log files without requiring an SDK in every application.
- **Lightweight infrastructure**: Avoid requiring a dedicated log aggregation platform as a prerequisite.
- **Self-hosted AI**: Use locally hosted LLM inference to keep application logs and source code within the organization's infrastructure.
- **Deployment-aware analysis**: Analyze the source code corresponding to the version actually running in production.
- **Human-readable output**: Focus on explaining operational and user impact, not just technical error details.

## Initial Technical Direction

The initial idea is to use:

- OpenTelemetry Collector for log collection and processing.
- A backend service for event handling and analysis.
- The application's source code at its deployed version, retrieved from its Git repository.
- A self-hosted LLM (e.g. vLLM) for generating explanations.
- Slack for notifications and follow-up discussions.

The exact architecture, data flow, and processing strategy will be explored during implementation.

## Non-goals

- Replacing full observability platforms (metrics, traces, and dashboards).
- Automatically fixing code or creating pull requests.
- Replacing on-call alerting and incident response systems.

## Potential Demo

The project will initially use small Rails and NestJS applications to simulate common production issues and demonstrate the end-to-end workflow. I chose these stacks because I use them at work, and the problem itself was originally identified during a catastrophic production incident.

My team jokingly calls this **DDD (Disaster-Driven Development)**. 😉