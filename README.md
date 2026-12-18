# Goal
Build an eval suite for this agent, and then a GitHub-based trigger that runs it. Do the evals first and the trigger last. The trigger needs the evals to exist before it can work.

# What you have
- Live-call access: you can run the agent's tools against the real database.
- A set of golden questions. Each one comes with a SLayer query (the reference query) that produces the correct answer from the database.
- A JSON file from an earlier run. That run asked the golden questions once and recorded what the agent's tools are and how they behave. Read it to understand the tool surface before designing anything.
- A plugin built for a different agent. It already has evals and security guardrails, and it fires on pushes, updates and GitHub Actions. I will give it to you. Study it to learn how it structures evals, which metrics it uses, how its guardrails work and how its trigger is wired.

# Key constraint: grade the query, not the data
The underlying data changes over time, so comparing answer values against a stored expected answer will break. Instead, judge whether the agent's SLayer query is correct against the golden SLayer query. If the query is right, the answer is right, whatever the data looks like today. Design the grading around this. For example, you can compare the generated query to the golden one for semantic equivalence (same measures, dimensions, filters, grain, joins). You can also run both live and compare, but only as a supporting check. Propose the approach and confirm it with me before relying on it.

# Task
1. Study the plugin once I provide it. Work out how its evals are built and which metrics it uses. Keep the same metrics, adapted to this agent.
2. Recreate the evals for this agent using the golden questions, the golden SLayer queries and the tool JSON.
3. Only after the evals work and I have approved them, build the GitHub trigger. The trigger should run these evals, and the security guardrails where the plugin has them, on push, update and GitHub Actions events, the way the plugin does.

# Before you write any code
Stop and ask me questions first. Do not start building until I answer.
1. Ask which metrics I want. List the metrics you found in the plugin and ask me to confirm, remove or add to them. Ask about thresholds and pass/fail criteria too.
2. Ask anything else you are unsure about. For example: how to grade query equivalence, how many runs per question, how to handle non-determinism, where results should be stored, what the guardrails should cover, which repo and branches, and what should block a merge.
Ask in one batch where you can. Use the question tool so I can pick options quickly.

# Working rules
- Use the plugin's metrics, structure and conventions. Do not invent new ones without asking.
- Show me the eval design (metrics, grading method, file layout) and get my approval before implementing.
- Run the evals live on at least a few golden questions to prove they work before calling them done. Report the results, including any failures.
- Do not start the GitHub trigger until I say the evals are good.
- Keep secrets, tokens and credentials out of the repo and out of the logs.
