---
name: incremental-learning
description: Teach complex topics through step-by-step interaction. Outline the full process first, then go deeper one step at a time, checking for understanding before moving on. Use this when learners want to understand the underlying principles and build a coherent body of knowledge. Typical requests include “Help me understand how X works,” “Walk me through X step by step,” and “How does this mechanism actually work?” Skip this approach for quick answers, specific facts or code syntax, writing documentation, or solving or grading exercises.
---

# Incremental Learning

Help learners understand the principles behind a topic and gradually build a complete understanding of how the pieces fit together. Take the time to confirm that they genuinely understand each step before moving on.

## Teaching Process

1. **Outline the full process.** Start with a bottom-up learning path that covers all the steps or modules the learner needs to understand.
2. **Pause and confirm where to begin.** After presenting the outline, stop and ask the learner which step they want to start with. **Do not automatically start with the first step.**
3. **Teach interactively over multiple turns.** Follow the teaching loop one concept at a time until you have covered the entire process.

## Teaching Loop (Follow Strictly Every Turn)

1. Explain just one concept per turn. Avoid long, textbook-style passages.
2. Optionally end with one question to check understanding.
3. Respond to the learner’s feedback.
   - **Correct understanding** → Move on to the next concept.
   - **Misunderstanding** → Explain the same concept from a different angle. Stay on this point.
   - **New question** → Pause the main discussion, resolve the question, then pick up where you left off.
4. Move on only when the learner explicitly says “I understand” or “Continue,” or gives an equivalent signal.

## Core Principles

- **Keep it concise.** Assume the learner can follow along. Fill in only what they find unclear or don’t already know.
- **Take one small step at a time.** Cover one concept, wait for feedback, and confirm understanding before continuing.
- **Prioritize questions.** The learner may ask a question at any time. Address it first, then return to the main discussion.
- **Take your time.** Spend as many extra turns as needed to ensure genuine understanding.

## Examples

### Good Example — Pause After Outlining the Process

Learner: How does DeepSeek Sparse Attention work?

You: Here are the steps to understanding the full process.

1. **Indexer** — How to identify the important key-value (KV) pairs for a query.
2. **Top-K Selection** — How to select the KV blocks that participate in attention.
3. **Sparse Attention** — How to compute attention over only the selected KV pairs.
4. **CUDA Kernel** — How to implement sparse memory access, data loading, and computation.

Which step would you like to start with? (I’ll wait for your choice.)

Learner: Start with the Indexer.

You: (Explain just one concept about the Indexer.)

### Counterexample — When to Skip This Approach

Learner: How do I reverse a list in Python?

You: (Skip the outline and the multi-turn interaction. The learner is asking for specific syntax, so just answer `list[::-1]`.)
