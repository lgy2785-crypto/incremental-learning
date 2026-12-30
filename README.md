# Incremental Learning

English · [简体中文](README.zh-CN.md)

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-22543d)](skills/incremental-learning/SKILL.md)
[![License](https://img.shields.io/badge/license-Apache_2.0_or_later-blue)](LICENSE)

Learn a complex topic one concept at a time. Your assistant outlines the path, lets you pick a starting point, and waits for your go-ahead before moving on.

## Installation

From your project directory, run the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js and npm installed.

```sh
npx skills add lgy2785-crypto/incremental-learning
```

For a project-level Codex installation with the default choices, run this instead.

```sh
npx skills add lgy2785-crypto/incremental-learning --agent codex --yes
```

For manual installation, download the repository and copy [skills/incremental-learning](skills/incremental-learning) into your assistant’s skills directory. Keep the folder name and its `SKILL.md` together.

## Try it

> Walk me through how a database index speeds up a query. I already know SQL, but I want to understand what happens under the hood.

## Example conversation

**Assistant**<br>
We can cover four steps.

1. What a full table scan reads
2. How a B-tree guides a lookup
3. How the database retrieves a matching row
4. When a full scan can be faster

Where would you like to start?

**You**<br>
I know how scans work. Start with step 2.

**Assistant**<br>
Imagine a B-tree node with two boundaries, 20 and 50. Its three branches cover keys below 20, from 20 up to 50, and 50 or higher. Each boundary helps rule out branches. Which branch would you follow for key 37?

**You**<br>
The middle one. Does that mean we found the row?

**Assistant**<br>
You picked the right branch. So far we only know where to look next. The next node might narrow the search again. Ready to continue?

## How it works

The [teaching instructions](skills/incremental-learning/SKILL.md) tell the assistant to pause after the outline, explain one idea per turn, and answer follow-up questions before resuming. If something is unclear, the assistant tries a different explanation. Say “Continue” when you're ready.

Quick syntax questions like “How do I reverse a Python list?” still get a direct answer.

## License

[Apache License, Version 2.0 or later](LICENSE).
