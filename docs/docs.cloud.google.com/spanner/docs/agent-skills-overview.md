---
name: documents/docs.cloud.google.com/spanner/docs/agent-skills-overview
uri: https://docs.cloud.google.com/spanner/docs/agent-skills-overview
title: Spanner agent skills
description: Spanner provides agent skills that help your agent accomplish common tasks.
data_source: docs.cloud.google.com
---

Spanner provides agent skills that help your agent accomplish common tasks, including provisioning databases, designing schemas, mapping relational tables to property graphs, and tuning queries. Agents that use these skills can accomplish these tasks with higher fidelity than agents that don't use them.

Agent skills provide AI agents specific, succinct information in the form of instructions, references, scripts, and templates. An agent can use this information repeatedly to complete tasks more accurately and reliably. For more information about the agent skill open-source standard, see the [Agent Skills](https://agentskills.io/home) site.

## Available agent skills

The following sections describe the agent skills that Spanner provides. To install one of these skills, see [Install an agent skill](https://docs.cloud.google.com/spanner/docs/agent-skills-overview#install-agent-skill) .

### Skill: Spanner basics

The Spanner basics skill is named [`spanner-basics`](https://github.com/google/skills/tree/main/skills/cloud/spanner-basics) . This skill provides core workflows for administering and developing with Spanner, including provisioning instances and databases, designing schemas and primary keys, writing SQL queries and client library code, and diagnosing performance issues. It also covers GoogleSQL and PostgreSQL dialect usage, Identity and Access Management (IAM) security, Terraform, and the Spanner remote Model Context Protocol (MCP) server.

For more information, view the skill's [`SKILL.md`](https://github.com/google/skills/blob/main/skills/cloud/spanner-basics/SKILL.md) file.

### Skill: Spanner Graph relational-to-graph conversion

The Spanner Graph relational-to-graph conversion skill is named [`spanner-relational-to-graph`](https://github.com/google/skills/tree/main/skills/cloud/spanner-relational-to-graph) . This skill analyzes existing Spanner relational schemas and generates `CREATE PROPERTY GRAPH` data definition language (DDL) statements without modifying the underlying tables. Agents use this skill to map entity tables, join tables, and foreign keys into property graph node and edge definitions while avoiding common DDL compiler errors.

For more information, view the skill's [`SKILL.md`](https://github.com/google/skills/blob/main/skills/cloud/spanner-relational-to-graph/SKILL.md) file.

### Skill: Spanner Graph schema design best practices

The Spanner Graph schema design best practices skill is named [`spanner-graph-schema-best-practices`](https://github.com/google/skills/tree/main/skills/cloud/spanner-graph-schema-best-practices) . This skill helps design, review, and optimize schemas for Spanner Graph. Agents use this skill when evaluating the choice of a schematized or schemaless design, choosing optimal table layouts that benefit graph query performance and maintainability, and selecting primary keys and indexes.

For more information, view the skill's [`SKILL.md`](https://github.com/google/skills/blob/main/skills/cloud/spanner-graph-schema-best-practices/SKILL.md) file.

### Skill: Spanner Graph query tuning best practices

The Spanner Graph query tuning best practices skill is named [`spanner-graph-query-tuning`](https://github.com/google/skills/tree/main/skills/cloud/spanner-graph-query-tuning) . This skill tunes ISO-standard Graph Query Language (GQL) queries for Spanner Graph by using query rewrites, execution plan diagnostics, and query hints. Agents use this skill to identify performance bottlenecks in execution plans, reduce intermediate result sizes and traversal fan-out, and optimize path queries.

For more information, view the skill's [`SKILL.md`](https://github.com/google/skills/blob/main/skills/cloud/spanner-graph-query-tuning/SKILL.md) file.

## Install an agent skill

To install these skills, you need [Node.js](https://nodejs.org/en/download) , which includes `npx` .

To install an agent skill, run the following command in your terminal:

```bash
npx skills add google/skills --skill=SKILL_NAME
```

Replace `SKILL_NAME` with the name of the skill to install, such as `spanner-basics` or `spanner-graph-schema-best-practices` . When you run `npx skills add` , the command prompts you to select the agents to configure and the installation scope (project or global).

## What's next

- To learn more about agent skills, see [Agent Skills Overview](https://agentskills.io/home) .
- To view the list of agent skills available for Google Cloud products, see [`google/skills`](https://github.com/google/skills#agent-skills) .
