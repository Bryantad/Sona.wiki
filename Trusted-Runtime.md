# The trusted runtime without the jargon

The language describes instructions. The runtime carries them out. Sona 0.16.0 adds APIs for tracking long-running work, local models, service failures, and permission decisions.

These advanced contracts are primarily **Python integration APIs**. A `.sona` script does not gain durable recovery merely because a function is named “workflow.” No new language syntax is introduced.

## A concrete example

Imagine an application that reads a document, asks a local model for a summary proposal, and waits for approval to write it. A workflow tracks stages; an AI service owns inference; a proposal holds suggested data; an effect decision records permission. The actual write outcome is separate. A journal can retain lifecycle facts after interruption. Reopening it does not automatically repeat the write.

Permission is not success, persisted state is not resumed work, and a model suggestion is not authority.

| Need | Contract |
| --- | --- |
| Persist and explicitly recover steps | [Workflows](Workflows) |
| Manage bounded service restart | [Services](Services) |
| Publish typed information | [Events and Messages](Events-and-Messages) |
| Buffer finite messages | [Channels](Channels) |
| Bound tasks/cooperate with cancellation | [Tasks and Resources](Tasks-and-Resources) |
| Represent scoped permission/approval | [Effects and Capabilities](Effects-and-Capabilities) |
| Inspect facts | [Runtime Status](Runtime-Status) |

## Inspect first

```bash
sona workflow list --format text
sona runtime status --format text
sona service status
sona doctor --format json
```

Status commands do not start or resume workflows. Workflow inspection can repair a derived snapshot from authoritative journal events. The CLI cannot count services owned by another process. Resource reports do not enforce CPU/memory limits.

Owners poll workflow delays/deadlines and acknowledge cancellation. Task cancellation is cooperative; it cannot forcibly stop arbitrary Python code. These contracts are not an operating-system sandbox.
