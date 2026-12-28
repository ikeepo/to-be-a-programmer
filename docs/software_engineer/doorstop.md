# [doorstop](https://doorstop.readthedocs.io/en/latest/)

# 1. Core Model

## 1.1 Items as YAML files

Each individual requirement (or test case) is stored in a single human-readable YAML file with Markdown text, typically using keywords like "shall," "should," or "may" to prescribe system behavior.

In systems and software engineering (such as ISO/IEC/IEEE 29148), a requirement is a formal statement that translates a stakeholder need into a specific capability, function, constraint, or quality that a system must possess to solve a problem or achieve an objective.

## 1.2 Documents as directories

A folder of item files forms a document.

SRD: software requirements document

SDD: software design document

HLT: high-level tests

## 1.3 Tree hierarchy & traceability links

## 1.4 AUtomated validation & publishing

# 2. doorstop vs DDD

Can doorstop be used to help me organize a DDD model?

While it's true that the code itself becomes the primary model during deeper development, at the very beginning you still need somewhere to write down the results of Event Storming—you can't write all the code immediately, right? So a requirements management tool actually works as a coder-centric Event Storming tool and an informal, initiating DDD model blueprint.

Acts as a bridge—not a duplicate:

- Discovery phase: Capture rough events, terms, and rules freely in Doorstop (with reviewed: false for anything uncertain).

- Blueprint phase: Group surviving items into candidate Bounded Contexts and invariants (shall / should).

- Implementation phase: Once a piece of the model stabilizes in code and tests, let the code become the source of truth for entities and fields, and keep Doorstop focused only on the high-level REQ / INV intent that explains why the code exists.

# 3. doorstop vs reqview

Doorstop lacks the built-in ISO/IEC/IEEE 29148 scaffolding that tools like ReqView provide.

That is the exact trade-off between a minimal "requirements-as-code" tool (Doorstop) and a dedicated requirements management platform (ReqView).

[strictdoc](https://github.com/strictdoc-project/strictdoc) enables tamplate like this.

and strictdoc offers code-to-requirement

# 4. Extensions

- [doorstop-to-mermaid](https://github.com/sarnold/doorstop-to-mermaid)
