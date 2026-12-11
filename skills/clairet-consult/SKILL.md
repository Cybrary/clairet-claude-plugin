---
name: clairet-consult
description: Check a planned AI use case against this organization's AI policy, the AI tools colleagues already use, and its AI learning material. Use when the user is planning to build, adopt, or set up something that uses AI, such as an agent, a model, an automation, an AI feature, or putting company or customer data into an AI tool.
---

# Clairet consult

Clairet holds this organization's published AI policy, a count of the AI tools its people already use, and its AI learning material. The `consult_clairet` tool on the Clairet connector returns all three for the signed-in user's organization.

## When to call it

Call `consult_clairet` once per AI use case, when the user is planning one: choosing or setting up an AI tool, building an agent or AI feature, or putting company or customer data into an AI tool.

Don't call it for:

- questions that don't involve building or adopting AI, such as ordinary coding or writing help;
- a use case you already consulted on in this conversation;
- a proposal the user is drafting, reviewing or submitting with Clairet's proposal tools, which already carry the policy, risk and compliance context.

If `consult_clairet` isn't available, carry on without it.

## Using the result

- **publishedPolicy**: say which policy conditions bear on the plan and why. Summarize the condition; don't quote the policy at length.
- **relatedWork**: mention tools colleagues already use for similar work where they are relevant. These are counts only and name nobody. A tool that isn't listed means nobody has reported it, not that nobody uses it.
- **learningContent**: offer the material that fits the use case, by title.
- **sectionsOmitted**: a section listed here could not be read with the user's access. It is unknown, not empty. Never tell the user the organization has no policy, no related work or no learning material because of a section listed here.
- **provenance**: cite it when your answer relies on the result.
