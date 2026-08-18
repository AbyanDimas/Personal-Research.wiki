# Topic Name, Page Template

Copy this structure when starting a new tutorial or research write up, the same way the OpenStack DevStack Lab is split. Splitting into separate pages keeps each one short enough to actually read, and keeps the sidebar organized as more topics get added.

## Suggested page set for a new topic

Rename the placeholders and remove what does not apply.

1. Topic Overview, what the topic is, why it is worth doing, environment and setup summary, and an architecture or flow diagram if relevant. Mermaid works natively in GitHub wiki.
2. Topic Prerequisites, anything that has to exist before the main steps, accounts, packages, environment prep, resource requirements.
3. Topic Installation or Topic Execution, the actual step by step, with full commands and config files, not abbreviated snippets.
4. Topic Verification and Limitations, how to confirm it worked, common failure points, and what the approach does not cover.
5. Topic References, official docs or sources used, linked back to Overview and Home.

## Section skeleton to paste into each page

```markdown
# Topic, Page purpose

## Context
Why this page exists, one or two sentences.

## Steps and content
The actual work, commands, configs, diagrams.

## Common issues
List of what tends to break and why.

## Next
Link to the next page in the sequence.
```

## Checklist before publishing a new page

Confirm the page is linked from Home.
Confirm the page is linked from Sidebar under the right topic group.
Confirm diagrams use mermaid where they help, architecture, flow, sequence.
Confirm commands are copy pasteable as is, with no placeholder brackets left in code blocks.
Confirm the References page lists actual sources, not general claims.

Once a new topic pages exist, add it as its own section in Home and its own group in the sidebar, and remove it from Roadmap if it was listed there.