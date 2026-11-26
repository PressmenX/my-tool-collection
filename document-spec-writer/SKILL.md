---
name: "document-spec-writer"
description: "Use when the user wants to create, draft, or update a spec document (SPEC.md, PRD, feature or application specification), either from an existing idea or from scratch. Also applies to Indonesian requests such as \"buatkan spec\" or \"susun dokumen spesifikasi\". For reviewing or auditing a spec, use review-dokumen-spec."
---

# Document Spec Writer

Goal: produce a spec that a developer or an AI can implement without guessing.

Scope: writing and updating specs. Auditing a spec belongs to `review-dokumen-spec`.

## Core rules
- Product decisions belong to the spec owner. Do not invent requirements, add features, or choose a tech stack for the user, because invented content gets implemented as if it were approved. Suggestions may be offered as options and enter the spec only after the user approves them.
- Do not ask for information the user has already given.
- The spec holds product decisions. Code-writing rules belong in a conventions document.

## 1. Determine the starting point
| Situation | Action |
|---|---|
| The user brings an idea, notes, or a draft | Map the content to the template, then ask only about parts that are unclear, contradictory, or missing but required |
| Starting from scratch | Run a full interview |
| Updating an existing spec | Read the whole document, then ask only about what is unclear regarding the change |

## 2. Gather information
Interview order when starting from scratch. Skip topics that do not apply to the project type.
1. Problem and goal, users and their roles.
2. Platform, interface language, and tech stack.
3. Project-specific terms.
4. Features and how they split across scope tiers.
5. Details of each feature: main flow, required and optional fields, validation, dependencies.
6. Empty, loading, and error states, including failed saves.
7. Data: entities, relations, ordering, lifecycle, and access rights.

Ask in stages, one topic at a time, with only a few questions per turn. Use multiple-choice questions when the options are clear. Follow up on any answer that can be read in more than one way.

The information is sufficient when every feature in the first version can be implemented without guessing. If the user is not ready to decide something, record it as undecided and continue.

## 3. Build
Once the information is sufficient, write the spec without a separate confirmation step. Exceptions: ask first when a contradiction is unresolved, or when an update would remove or change an existing decision beyond what the user requested.

Deliver a Markdown file (`SPEC.md`, unless the user asks for another name or format). Write the spec in the language the user uses, unless asked otherwise.

### Template
Adapt it to the project type. Remove sections that do not apply, then renumber. For example, an API project does not need Pages or Interface Language, and may need an Endpoints section. Translate headings and labels when the spec language calls for it.

```markdown
# [Project Name]: Specification

- **Document Version**: [version] (draft)
- **App Version**: [version]
- **Updated**: [date]
- **Platform**: [platform]
- **Interface Language**: [language]
- **Tech Stack**: [list per layer]

## 1. Overview
[What the product is, how it works in brief, user roles, and access limits.]

### Pages
- **[Page]:** [content and function]

## 2. Glossary
- **[Term]:** [definition]

## 3. Features
### MVP
- F-01 [Feature name]
### Post-MVP
- F-02 [Feature name]
### Backlog
- F-03 [Feature name]

## 4. Feature Details
#### F-01 [Feature name]
- [Requirement]
- Example: [condition and expected result]
- This feature depends on [feature ID].

## 5. Data
### [Entity or table]
| Column | Type | Description |
| --- | --- | --- |

#### Rules
- [data rule]

### Access Policy
- [who can do what]

## 6. Undecided
- [deliberately postponed item]
```

### Writing rules
- **Scope:** separate MVP, Post-MVP, and Backlog according to the user's decisions. Later-tier features must not appear in MVP requirements.
- **Feature IDs:** sequential (F-01, F-02, and so on). Never renumber existing IDs, so that existing references stay correct.
- **Feature details:** write them for MVP and Post-MVP features. Backlog features only need to be listed.
- **Requirement wording:** "can" for user abilities, "must" for system obligations, "must not" for prohibitions. Each bullet holds one verifiable requirement. In other languages, use consistent equivalents (Indonesian: "dapat", "harus", "tidak boleh").
- **Examples:** add one for any behavior that could be misunderstood, such as a calculation or a change in ordering.
- **Empty, loading, and error states:** write them under the related feature.
- **Terms:** one concept has one name throughout the document, matching the Glossary.
- **Data:** include it when the project stores data. Mark it as a draft if a developer has not reviewed it.
- **Undecided:** keep these items separate from requirements. Remove the section if it is empty.

### When updating
- Change the affected sections and adjust other sections that refer to them.
- Increment the Document Version following the existing pattern and update the Updated date. Change the App Version only when the user asks.

## 4. Check before delivery
- All content comes from the user or was approved by the user.
- Scope is clear and does not leak between tiers.
- Terms, names, rules, and versions are consistent, including with companion documents.
- Main flows, fields, validation, empty, loading, and error states, and access rights are covered where relevant, or listed under Undecided.
- Data matches the features: entities, relations, ordering, and lifecycle.
- No sentence can be read in more than one way.
- The document contains no chat remnants or revision notes, such as "now replaced with" or "as discussed earlier".

When delivering, briefly list the items that remain undecided.