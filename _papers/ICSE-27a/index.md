---
key: ICSE-27a
permalink: /papers/ICSE-27a/
short_name: ICSE '27
title: "SpecTrace: Automatically Auditing the MCP Tool Servers Behind AI Agents for Protocol Compliance"
bib: |
  @inproceedings{BatoleMankeNguyenRajan2027,
    author = {Fraol Batole and Ruchira Manke and Tien N. Nguyen and Hridesh Rajan},
    title = {SpecTrace: Automatically Auditing the MCP Tool Servers Behind AI Agents for Protocol Compliance},
    booktitle = {ICSE: The 49th International Conference on Software Engineering},
    location = {Dublin, Ireland},
    month = {April 25-May 1},
    year = {2027},
    abstract = {AI agents are increasingly integrated into real software systems through the Model Context Protocol (MCP), an emerging standard that lets an agent call external tools and read data sources. Each tool is supplied by a separate MCP server. Because anyone can publish one, these servers are largely third-party code that runs with direct access to a user's files, databases, and shell. They have become critical infrastructure for agent-based software, yet it remains unclear whether they actually enforce the protocol's security requirements. The consequences of this gap are already evident. A command-injection vulnerability in the official AWS MCP server enabled remote code execution on the user's host. Notably, the security rules that could have exposed such flaws are already stated in plain text in the MCP specification, but natural-language requirements cannot be directly checked against implementation code. In this paper, we present SpecTrace, which makes the specification automatically checkable. SpecTrace turns each server-side security rule in MCP into a machine-checkable logic one, and uses an LLM only for the narrow, local job of reading a server's source code into structured facts. A logic engine then decides compliance and reports, for every violation, the exact rule broken and the relevant line of code. We build a benchmark of 162 real MCP violations from bug-fixing commits across 48 open-source projects. Our evaluation shows that SpecTrace detects 55.6% of violations, against 29.0% for an LLM given the same rules as context and 19.8% for an LLM with none. Because compliance is decided by logic rather than prose, the result is deterministic, explainable, and inexpensive to run on every commit. We release the benchmark for further work on securing the AI-agent ecosystem.}
  }
kind: conference
download_link: spectrace.pdf
publication_year: 2027
tags:
  - d4
---
