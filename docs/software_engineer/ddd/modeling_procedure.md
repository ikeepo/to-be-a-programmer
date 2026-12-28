# DDD Modeling Procedure

# 1. Methods

## 1.1 [Context Mapper](https://contextmapper.org/docs/home/)

Context Mapper is a modular and extensible modeling framework for Domain-driven Design (DDD) and its strategic patterns

### 1.1.1 Practice Examples

- [Event-Driven Service Design: Five Steps from Event Storming to OpenAPI and Camel Flow](https://ozimmer.ch/practices/2022/01/13/EventDrivenServiceDesignDemo.html)

### 1.1.2 This need user has already be familiar with DDD

From this perspective, a better solution is not create a new protocol like context mapper(actually no one use it), but create a DDD standard template for the strictdoc.

## 1.2 [JHipster Domain Language](https://www.jhipster.tech/jdl/intro) (JDL)

A lightweight, text-based modeling language where you define your domain entities, enums, fields, and relationships (OneToMany, ManyToOne, etc.) in a single .jdl file. and can see the UML immeriately in [JDL Studio](https://github.com/jhipster/jdl-studio/) which is inspired by [nomnoml](https://github.com/skanaar/nomnoml)

## 1.3 [ddd-toolbox](https://github.com/poulainpi/ddd-toolbox)

A free, open-source platform combining Event Storming (with predefined Events/Commands/Aggregates and smart spacing), Domain Storytelling, and Bounded Context Canvases.

## 1.4 [structurizr](https://structurizr.com)

C4 Model as Code

# 2. Best Practice

What I'm looking for is actually a kind of template. DDD Toolbox is an Event Storming drawing template specifically designed for DDD. Because each icon is designed specifically for a DDD concept(purpose-built icons add semantic meaning to icon), we can transform the icon back into a precise language item—and maybe create a plugin to turn a DDD Toolbox diagram into StrictDoc requirements. Since StrictDoc can link code and requirements, we could finally connect the visual icon directly to the code.

This can turn workflow into a clean, end-to-end traceability pipeline.

```mermaid
flowchart TD
    subgraph Visual["Visual Layer (Discovery)"]
        ICON["DDD Toolbox Icon<br/>Aggregate: HouseInspection"]
    end

    subgraph Spec["Specification Layer (Requirements)"]
        SDOC["StrictDoc .sdoc<br/>UID: AGG-001<br/>DDD_TYPE: Aggregate"]
    end

    subgraph Code["Implementation Layer (Verification)"]
        SRC["Source Code<br/>class HouseInspection"]
        TST["Unit Tests<br/>test_inv_001"]
    end

    ICON -->|"export JSON / plugin"| SDOC
    SDOC -.->|"@relation(AGG-001)"| SRC
    SDOC -.->|"@relation(INV-001)"| TST
    SRC -.->|"verified by"| TST

```
