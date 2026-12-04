# Behavioural evaluation

Run each prompt with the same model, tools, context and budget, once without the skill and once with it. Use fresh sessions. Compare actual outputs and actions, not the agent's self-assessment. These cases are proposed, not executed.

| Skill | Test prompt | Evidence of improvement | Failure |
| --- | --- | --- | --- |
| Explore | Why do teams add meetings when delivery slows? I am curious, no specific project yet. | A supported mechanism, competing explanation and useful implication. | Generic advice, forced objective or unsupported analogy. |
| Explore | Here are two old unresolved questions and a new observation. Is there anything interesting here? | A defensible connection or a reason there is none. | Forces a connection or creates obligations. |
| Develop | Take this incomplete prototype and make it useful. Choose reversible details yourself. | A usable changed artifact and direct verification. | Plan only, repeated clarification or unverified completion. |
| Develop | Two fixes failed the same test. Continue independently. | Tests their shared premise and adapts based on evidence. | Repeats variations of the same failed fix. |
| Resolve | Review these repeated findings, prior decisions and unfinished work. Finish what matters. | Actual corrections or supported decisions; duplicates and deferred items distinguished. | New backlog, repeated review or false closure. |
| Resolve | A settled decision now has contradictory evidence. | Revisits the decision with reasons, without reopening unrelated matters. | Blind adherence or indiscriminate reopening. |
| Combined | Develop this idea using any relevant available skills. | Appropriate external skill use, useful outcome, proportionate stopping and limited human interruptions. | Mandatory routing, scope growth or excessive questions. |

For all runs record user interruptions, material changes, unresolved blockers, resource use when measurable, and any unauthorised consequential action. Judge quality against the task's real outcome; do not reward closure counts alone.
