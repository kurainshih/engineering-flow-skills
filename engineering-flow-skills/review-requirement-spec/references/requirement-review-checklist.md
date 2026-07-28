# Requirement Review Checklist

## Intent and scope

- Is the user-visible problem stated separately from the proposed solution?
- Are goals, non-goals, and success criteria explicit?
- Are affected and unaffected actors identifiable?
- Are permissions and ownership rules clear?

## Behavior

- What triggers the flow and what preconditions apply?
- What is the normal outcome?
- What can fail, time out, retry, cancel, or partially complete?
- Are state transitions and terminal states unambiguous?
- Are duplicate requests, concurrent actions, and repeated execution defined?
- Are validation errors and externally visible errors defined?

## Data and compatibility

- Which data is created, changed, retained, or removed?
- Are historical data, default values, migration, and rollback expectations defined?
- Must old clients, messages, jobs, or API consumers remain compatible?

## Language and evidence

- Do terms match `CONTEXT.md` and existing specs?
- Does the requirement claim current behavior that contradicts code or tests?
- Is every unknown labeled as an assumption or question?

## Exit test

The review is ready for impact analysis only when confirmed requirements can be restated as concrete observable scenarios and remaining non-blocking assumptions are visible.
