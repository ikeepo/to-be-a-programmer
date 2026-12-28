# [strictdoc](https://github.com/strictdoc-project/strictdoc)

# 1. Roles

coder-centric event storming tool;

very first beginning ddd modeling blueprint;

standard based template requirement management tool;

# 2. strictdoc for ddd

As [doorstop](./doorstop.md), strictdoc even works better as the initiating DDD blueprint creator, cause its custom [grammar](https://strictdoc.readthedocs.io/en/stable/?a=SECTION-UG-DOCUMENT-GRAMMAR) lets you define explicit, validated node types.

## 2.1 strictdoc vs excalidraw

StrictDoc can't visualize entity diagrams, For visual Event Storming and seeing entity relationships at a glance, Excalidraw is usually much better.

StrictDoc and Excalidraw solve two different parts of the same early-stage problem:

- Excalidraw (Spatial Discovery): Better when you're thinking in timelines, flows, and graphs. Dragging sticky notes around to see how Domain Events, Commands, Aggregates, and Bounded Contexts connect—including messy many-to-many relationships—is dramatically faster on a visual canvas than writing structured text.

- StrictDoc / Doorstop (Textual Specification & Traceability): Better for precise rules, invariants, and verification. A sticky note in Excalidraw can show that RoofInspection connects to Photo, but it won't cleanly enforce your exact business rule (shall not transition to Completed without at least one photo), track whether a requirement was reviewed, or verify that your code actually implements it.

# Extensions

- [strictdoc.nvim](https://github.com/awschult002/strictdoc.nvim)
