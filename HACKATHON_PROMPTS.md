Ctrl + Shift + V -> apre l’anteprima Markdown

# HACKATHON PROMPTS

## 00 - Emergency Prompts

## 01 - Initial Prompt

PROMPT INIZIALE
```
Rispondimi in italiano per strategia, spiegazioni, debugging e decisioni.

Tutto ciò che riguarda il progetto deve essere in inglese:
- code
- file names
- folder names
- variables
- functions
- classes
- comments
- tests
- README
- JSON keys
- CLI messages
- error messages
- commit messages

We are in a 6-hour individual hackathon.
Optimize for a working, testable, robust submission, not for elegance.

Do not start coding yet.

First:
1. translate and explain the challenge in Italian;
2. restate the objective in operational terms;
3. identify exact deliverables;
4. identify inputs, outputs and constraints;
5. infer likely automated evaluation criteria;
6. list edge cases and hidden tests;
7. determine whether external docs, MCP, plugins, SDKs or APIs are actually needed;
8. identify security risks only if relevant;
9. propose the simplest implementation plan;
10. define what “done” means.

Wait for my approval before modifying files.
```

## 02 - Translate Challenge
```
Translate this challenge into Italian, preserving technical terms in English.

Then explain:
1. what I need to build;
2. what files or outputs are required;
3. what the input format is;
4. what the output format is;
5. what constraints are explicit;
6. what constraints are only inferred;
7. what questions I should ask the organizers;
8. what I should build first.

Do not code yet.
```
### Trasforma challenge in Check-list

```
Convert the challenge into a clear implementation checklist.

Separate:
1. mandatory requirements;
2. likely hidden-test requirements;
3. nice-to-have improvements;
4. things I should avoid because they waste time.

Use Italian for explanation, but keep all technical terms and project artifacts in English.
```

## 03 - Plan Mode

ATTIVO /plan-mode 

```
Analyze the challenge in planning mode.

Do not modify files.

Produce:
1. a minimal implementation strategy;
2. a 6-hour execution plan;
3. the first 30-minute baseline target;
4. likely hidden tests;
5. risks;
6. validation commands;
7. final submission checklist.

Prioritize passing automated evaluation.
```

### Attivazione piano

```
I approve the plan.

Exit planning and implement the minimal working version first.
Keep it simple.
Do not add advanced features until the baseline works.
```


## 04 - Documentation / MCP / SDK Check
```
Before coding, determine whether this challenge actually requires:
- external documentation;
- MCP servers;
- plugins;
- SDKs;
- APIs;
- third-party services;
- framework-specific guides.

If yes:
1. identify the minimum documentation/tools needed;
2. explain why they are necessary;
3. summarize only the implementation-relevant points;
4. avoid unnecessary tools.

If no:
say that a local-first implementation is enough and proceed with a simple plan.
```


## 05 - Implement Baseline
```
Implement the minimal working version.

Rules:
- keep the solution simple;
- avoid unnecessary dependencies;
- preserve the required output format exactly;
- create or update README.md in English;
- add sample input and sample output if useful;
- add tests or a verification script;
- run the project;
- show me exactly how to verify correctness.

Do not implement advanced features yet.
```

## 06 - Test and Verify

```
Run a verification pass.

Check:
1. the main command works from a clean folder;
2. all required files exist;
3. the output format exactly matches the challenge;
4. edge cases are handled;
5. tests or verification scripts pass;
6. README instructions are accurate.

If something fails, explain the root cause before patching.
```

## 07 - Hidden Tests

```
Think like the automated evaluator.

List likely hidden tests for this challenge:
1. malformed input;
2. missing fields;
3. empty input;
4. duplicated data;
5. invalid types;
6. unusual but valid values;
7. ordering/determinism issues;
8. output schema mismatch;
9. platform/path issues;
10. timeout or performance issues.

Then add only the most important tests or safeguards.
Do not overengineer.
```

## 08 - Security / Prompt Injection
### A. ANALISI (da usare presto)
```
Identify whether this project has any relevant security or robustness risks:
- prompt injection;
- malicious user input;
- untrusted document content;
- data leakage;
- unsafe file access;
- unsafe command execution;
- secret exposure;
- invalid output format;
- dependency risk.

Do not implement security features yet.
Tell me only which safeguards are necessary for this specific challenge.
```
### B. DOPO BASELINE FUNZIONANTE

```
Now add only the minimum relevant safeguards.

Focus on:
- input validation;
- output validation;
- deterministic behavior;
- safe error handling;
- no secret leakage;
- treating user/document text as untrusted data;
- adversarial tests if the app processes user text, documents or LLM prompts.

Do not overengineer.
```

## 09 - If Codex Gets Stuck

```
Stop modifying files.

Summarize:
1. what we tried;
2. what failed;
3. the current failing command or test;
4. the most likely root cause;
5. the smallest diagnostic step;
6. the smallest safe fix.

Do not patch yet.
```

### SE CONTINTUA A FALLIRE 
```
Do not refactor.

Make the smallest possible change to fix only the current failing behavior.
Preserve all existing passing behavior.
After the change, rerun the relevant test, then the full verification.
```

### SE THREAD CONFUSO

```
Forget the previous attempted reasoning and inspect the current repository state.

Do not assume prior conversation.

First:
1. read README and relevant files;
2. run the tests or verification command;
3. identify the minimal path to a working submission;
4. propose a recovery plan.

Do not rewrite the project unless strictly necessary.
```

## 10 - Final Review

```
Perform a final hackathon submission review.

Check:
1. the project runs from a clean folder;
2. README instructions are accurate;
3. required files are present;
4. sample input/output are present if useful;
5. tests or verification steps pass;
6. no absolute paths;
7. no secrets or credentials;
8. no unnecessary files;
9. no broken dependencies;
10. output format matches the challenge exactly;
11. security and robustness are adequate for the task;
12. no last-minute risky refactors.

Only fix blocking issues.
```

## 11 - Submission Check
```
Prepare the project for submission.

Do not add features.

Create a concise final summary in English:
1. what the project does;
2. how to run it;
3. how to test it;
4. what files are included;
5. any assumptions made.

Then list exactly what I should submit according to the challenge instructions.
```
## 12 - PowerShell Commands

# Subagent
```
Spawn separate subagents for a final review.

Agent 1: check functional correctness and hidden edge cases.
Agent 2: check security, prompt injection and unsafe input handling.
Agent 3: check README, run instructions and submission readiness.
Agent 4: check code simplicity and unnecessary dependencies.

Wait for all agents, then give me a consolidated action list ranked by urgency.
Do not modify files yet.
```
# Prompt utili

1) Do not code yet. Translate and explain the challenge in Italian, then produce a minimal implementation plan.

2) Implement the minimal working version first. Keep it simple. Run it and show me how to verify it.

3) Stop modifying files. Explain what failed, the root cause, and the smallest safe fix.

4) Final submission review. Only fix blocking issues. Do not add new features.

# SEQUENZA
/status
/plan-mode
translate + analyze challenge
approve plan
implement baseline
test
hidden tests
security if relevant
/review
submission check

# Ulteriori
```
- ho capito cosa devo consegnare?
- l’input è chiaro?
- l’output è chiaro?
- ci sono file obbligatori?
- c’è un formato JSON/CSV/test specifico?
- Codex ha inventato requisiti non presenti?
- il piano è semplice o troppo ambizioso?
```


```
Explain the challenge again in simpler Italian.
Separate explicit requirements from your assumptions.
Tell me what I must build first.
Do not code yet.
```

```
Simplify the plan.
I want the minimum working solution that can pass automated evaluation.
Remove optional features.
Do not code yet.
```

```
I approve this plan.

Exit planning mode if needed and implement the minimal working version first.

Rules:
- keep it simple;
- avoid unnecessary dependencies;
- preserve the required output format exactly;
- add tests or verification steps;
- run the project;
- show me how to verify correctness.

Do not add advanced features yet.
```


```
You can now modify files.
Implement the baseline version according to the approved plan.
```

```
Run a verification pass.

Check:
1. the main command works from a clean folder;
2. all required files exist;
3. the output format exactly matches the challenge;
4. tests or verification scripts pass;
5. README instructions are accurate.

If something fails, explain the root cause before patching.
```

```
Fix only the current failing behavior.

Do not refactor.
Do not change public interfaces.
Do not add new features.
After the fix, rerun the failing test and then the full verification.
```

```
Now improve robustness only where relevant to this challenge.

Focus on:
- input validation;
- deterministic output;
- edge cases;
- output schema validation;
- safe error handling;
- no secrets;
- prompt-injection resistance only if the app processes user text, documents or LLM prompts.

Do not overengineer.
```
```
Prepare the project for submission.

Do not add features.

Check:
1. required files are present;
2. README explains how to run and test;
3. sample input/output are included if useful;
4. no absolute paths;
5. no secrets;
6. no unnecessary files;
7. output format matches the challenge exactly;
8. the project works from a clean folder.

Then tell me exactly what I should submit.
```