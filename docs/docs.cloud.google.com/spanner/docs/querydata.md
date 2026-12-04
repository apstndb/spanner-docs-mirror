---
name: documents/docs.cloud.google.com/spanner/docs/querydata
uri: https://docs.cloud.google.com/spanner/docs/querydata
title: Query database in natural language with QueryData
description: Use QueryData to query Spanner databases using natural language.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

QueryData lets you translate natural language questions into dialect-specific queries for the data in your Spanner database for use in your applications and AI agents. You provide database-specific information in the form of context sets to improve query generation accuracy. To build and chat with stateful, multi-turn data agents in Spanner Studio or by using `DataAgent` resources, see [Build data agents with conversational analytics](https://docs.cloud.google.com/spanner/docs/build-data-agents-conversational-analytics) .

## Context sets

A context set is a collection of database-specific information that enables QueryData to generate queries with high accuracy. A context set includes templates, facets, and value searches that help QueryData understand your database schema and the business logic of your applications.

To learn more, see the following resources:

- [Context sets overview](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/context-sets-overview) ( [Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/context-sets-overview) )
- [Build context sets using the context engineering agent](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/build-context-sets) ( [Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/build-context-sets) )
- [Manage context sets in Spanner Studio](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/manage-data-agents) ( [Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/manage-data-agents) )

## QueryData

QueryData writes queries for your database by using context sets, translating natural language questions into accurate SQL queries.

To learn more, see the following resources:

- [QueryData overview](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/data-agent-overview) ( [Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/data-agent-overview) )
- [Test QueryData in Spanner Studio](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/inspect-data-agent)
- [Test QueryData for Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/inspect-data-agent)
- [Integrate QueryData with an application](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner/integrate-applications-data-agent) ( [Spanner Graph](https://docs.cloud.google.com/gemini/data-agents/querydata/spanner-graph/integrate-applications-data-agent) )
