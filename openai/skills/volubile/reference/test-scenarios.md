# Test scenarios

A test scenario simulates a call to an agent: a simulated caller talks with the agent, and the conversation is scored. The tools are listed only for an Editor or an Admin whose plan includes agent testing. When they are not listed, say that the user's role or plan does not include them, as rule 2 of `SKILL.md` says, and stop.

The tools write scenarios and read their results. Running a scenario is done in the Volubile app: tell the user to start the run there, then read the result here. A run started by the user uses the workspace's AI credits.

## The tools

- `list_test_cases` (`agentId`): the agent's scenarios. Read it before writing a new one, to add coverage instead of repeating it.
- `get_test_case`: one scenario in full.
- `create_test_case`, `update_test_case`, `delete_test_case`: saved at once, with no draft. Each agent has a maximum number of scenarios set by the plan: past it, `create_test_case` answers that the limit is reached. `delete_test_case` also deletes the earlier versions of the scenario and cannot be undone.
- `list_test_runs` (`agentId`): the runs, most recent first, 10 per page (`page` starts at 0). `testCaseId` keeps the runs of one scenario. `detail` set to `VERDICTS` adds the verdict of each criterion with its reason, and `TRANSCRIPTS` adds the conversation (only with `testCaseId`, one run per page).

## What a scenario holds

- `name`.
- `persona.prompt`: who the simulated caller is, what they want, how they behave, and their answer to every question the agent will ask (name, number, reason, choice between proposals). A caller with no answer improvises or goes silent.
- `evaluation.expectedOutcome`: what a successful call looks like, in plain words. Never empty or vague.
- `evaluation.criteria`, `evaluation.expectedToolCalls`, or both: a scenario with neither is refused.
  - A **criterion** is scored by a model on the conversation. Write it as a behavior ("The agent repeats the new date before ending the call"), not as words to say. Each one has its own `criterionId`. Keep to three: put a further detail inside the description of an existing one.
  - An **expected tool call** checks without a model which tools the agent really called: `CALLED`, `NOT_CALLED`, `CALLED_WITH` (its arguments) or `RETURNED` (its response). Its `name` is the tool as the agent sees it. In a condition, `{{ name }}` reads the argument `name` for `CALLED_WITH` and the field `name` of the response for `RETURNED`.
- `mocks`: the answer a tool gives during the run instead of running for real. Only transfers and workflows take a mock. A transfer or a workflow the agent reaches with no mock ends the run in error, with no verdict: mock every one the path can reach. The answer of a workflow mock has the same shape as the workflow's real answer: when the event log tools are listed, read it on a recent call that ran the workflow. Otherwise, say that the shape is assumed.
- `variables`: the values known at the start of the call. Left out, the run starts from the agent's current variables. To test an hour (closed hours, a transfer outside its hours), set `inputs.system.date` and `inputs.system.timeHHMM`.

A switched off action or an inactive step never runs: do not mock it or check it. Ask the user to switch it on in the Volubile app first.

## How to work

1. Say how many scenarios you plan and which ones, one line each, and wait for the user's agreement.
2. Check each one: the caller has every answer, the mocks agree with the caller (no slot offered that the caller must refuse), the criteria describe behaviors. Do not score the greeting.
3. Show each scenario and ask before writing it, like any other change.
4. After the user runs them, read `list_test_runs` with `VERDICTS`, then the transcript of the run that failed. A run stops after 30 turns of the simulated caller: before blaming the agent, check whether the conversation was cut. For a long path, write a caller who gives several facts per answer.
5. When the agent's behavior changes, review the scenarios that share its path, not only the one that failed.

`update_test_case` replaces `name`, `persona`, `evaluation` and `variables` with what you send: read the scenario first and send them back with the change. `variables` left out restart from the agent's current variables, so a time set for the test is lost. `description` and `mocks` left out are kept. Only the latest version of a scenario can be changed. A scenario that already ran comes back under a new `id`: use that one next.
