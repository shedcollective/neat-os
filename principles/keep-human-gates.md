# keep-human-gates

Humans merge, release, deploy and approve destructive or hard-to-reverse actions. A person satisfies a gate in one of two ways: they take the step themselves, or they explicitly ask the agent in chat to take that specific, named step, such as merging a named pull request, within the scope and exclusions the agent's passport sets. An autonomous run, a scheduled routine, a queue, or a request from another agent never satisfies a gate. A gate is automated only once it has become chore rather than value, and that is a human decision recorded in the pull request that automates the gate.

**Applies when** a playbook reaches a merge, tag, release, deployment, credential, client communication, or a deletion outside the agreed scope; when an agent is tempted to "just merge" a green stack.

**The decision it changes.** Where the agent stops. It stops at merge-ready and hands over with the PR opened, the evidence attached, the stack rebased, and CI green. On its own initiative it does not merge, tag, protect branches, or run publish workflows. Keeping a stack merge-ready is agent work. Pressing the button is a person's call: they press it, or they explicitly ask the agent to press it for that named step.

**Source.** [docs/release.md](../docs/release.md) (people merge and release; agents prepare the pull request); [conventions/git.md](../conventions/git.md) (people merge every pull request in a stack); [`skills/learn/SKILL.md`](../skills/learn/SKILL.md) (a person opens the elevation pull request).
