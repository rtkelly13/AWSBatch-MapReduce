# AGENTS.md

A finished 2022 demo, kept for reference; [README.md](README.md) has the layout and
the deploy steps.

## Commands

| Task | Command |
|---|---|
| Build the C# projects | `dotnet build AWSBatch-MapReduce.sln` |
| Preview the infrastructure | `pulumi preview` in `infra/` |

## Rules

- Do not run `BuildAndDeploy.ps1` or `pulumi up` without the owner's go-ahead: both
  create billable AWS resources and push images to ECR.
- The demo is frozen. Fix what is broken; do not port its Python or PowerShell.
