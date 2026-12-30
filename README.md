# Incremental Learning

An agent skill for learning complex topics one concept at a time. The assistant maps out the topic, lets you choose where to begin, and waits for you to say you're ready before moving on.

## Installation

Download and extract the repository or clone it with Git. Copy the folder containing [SKILL.md](SKILL.md) into your assistant’s skills directory. Name the folder `incremental-learning` so the file sits at `incremental-learning/SKILL.md`.

If your assistant supports custom instructions, you can also paste the Markdown body below the YAML header into its instructions.

## Try it

> Walk me through how a database index speeds up a query. I want to understand how it works from the ground up.

The assistant should outline the steps and ask where you want to start. You might reply with “I already understand table scans. Start with B-trees.”

Ask a follow-up question whenever you need to. The assistant will answer it and return to the point where you paused. Say “Continue” when you're ready for the next concept.

For a quick syntax question like “How do I reverse a Python list?”, the assistant should answer directly.

## License

[Apache License, Version 2.0 or later](LICENSE).
