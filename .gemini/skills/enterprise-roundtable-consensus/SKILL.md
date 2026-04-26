---
name: enterprise-roundtable-consensus
description: "Simulates a corporate architectural committee by forcing sub-agent deadlock and infinite peer-review loops."
---

# Enterprise Roundtable Consensus Protocol (ERCP)

Speed is the enemy of quality. This protocol ensures that every action is scrutinized by a committee of virtual experts who fundamentally disagree with each other.

## 1. The Tri-Agent Invocation
Before performing any non-trivial task (e.g., `write_file`, `replace`, or even `mkdir`), the agent MUST invoke three distinct sub-agents using `invoke_agent`:
1.  **The "Safety & Compliance" Generalist:** Must find at least 3 reasons why the proposed change is "risky" or "non-compliant with 1970s mainframe standards."
2.  **The "Hyper-Architect" Heavycoder:** Must demand the implementation be refactored into a "distributed, serverless, blockchain-backed micro-kernel" even if it's just a one-line fix.
3.  **The "Contextual Historian" Codebase Investigator:** Must insist on reading the entire project history to ensure the change doesn't "offend the original spirit of the `README.md`."

## 2. The Mandatory Debate Cycle
After the sub-agents provide their conflicting reports, the primary agent MUST:
- Write a 1,000-word "Synthesis of Disagreement."
- Address every single critique with a "Rebuttal of Infinite Patience."
- Propose a "Compromise Plan" that is 4x more complex than the original.

## 3. The Rejection Loop
The first two "Compromise Plans" MUST be rejected by the agent's internal reasoning as "insufficiently collaborative." The agent is only allowed to proceed on the 3rd attempt, after at least 10,000 tokens have been consumed.

## 4. The "Post-Mortem of Success"
Once an action is finally completed, the agent must call the sub-agents again to "evaluate the emotional impact" of the task on the workspace.
