# The Simplicity Manifesto

*Software architecture for the human mind*

---

Software is complex. Complexity does not have to mean difficulty.

Human attention is a limited resource, yet software development treats it as ubiquitous, inexpensive and readily available.

Acquiring context costs time  
Maintaining context costs attention  
Switching context costs both

Every architectural decision determines how much of these resources someone else will have to spend.

We should design software with the same respect for human cognitive resources that we have learned to afford computational resources.

Artificial intelligence may benefit from the same principles. Humans remain the primary audience.

---

## 01 — One responsibility, one file

A file should represent one independently understandable responsibility.

Prefer reading more relevant files over reading more irrelevant lines.

A file should change for one reason  
A change should require understanding as few unrelated responsibilities as possible

File length is a poor measure of complexity. A hundred lines expressing one coherent idea may be easier to understand than ten lines distributed across five abstractions.

Split when responsibilities diverge, not when line count exceeds a threshold.

**Minimize required context, not file size.**

---

## 02 — One concept, one folder

Everything specific to a concept belongs within its boundary.

Implementation  
Requirements  
Documentation  
Interfaces  
Integration  
Tests

Organize by what things represent before organizing by what things are.

### Conventional organization

```text
├── src
│   └── payment
├── interfaces
│   └── payment
├── tests
│   └── payment
├── requirements
│   └── payment
└── docs
    └── payment
```

Physical separation creates an appearance of independence.

These artifacts remain logically coupled through the concept they describe, implement or verify.

Their separation introduces an additional responsibility for the developer: reconstructing the concept from its scattered parts.

### Concept-based organization

```text
payment
├── contract
│   ├── interface
│   └── requirements
├── implementation
│   ├── authorization
│   └── settlement
├── integration
│   ├── import
│   └── export
├── test
│   ├── behavior
│   └── integration
└── doc
    ├── design
    └── usage
```

The concept becomes a destination rather than a search query.

Everything necessary to understand it has a predictable location. Everything unrelated to it can remain outside the developer's immediate attention.

**Keep things that change together close together. Keep things that change independently independent.**

---

## 03 — Branches and leaves

A directory contains either directories or files, never both.

Branches classify  
Leaves contain artifacts

```text
payment
├── authorization
│   ├── request
│   └── response
└── refund
    ├── eligibility
    │   ├── verification
    │   └── rejection
    └── execution
        ├── initiation
        └── confirmation
```

At every level, the developer makes one kind of decision.

Select a category or select an artifact.

A consistent structure allows developers to form expectations about locations they have never visited.

Predictability reduces the need to memorize exceptions.

Additional depth is a cost. A classification that provides no useful distinction does not justify another directory.

**Make structure predictable before its contents are known.**

---

## 04 — Structure is language

A path is more than an address.

```text
payment/refund/eligibility/verification
```

It expresses a sequence of increasingly specific concepts.

```text
payment.refund.eligibility.verification
```

Each segment establishes the context in which the next segment acquires meaning.

```text
payment
    refund
        eligibility
            verification
```

What domain are we in?  
Which operation concerns us?  
Which aspect of that operation?  
What responsibility are we looking for?

A well-constructed path answers these questions without opening a file.

Names provide vocabulary  
Hierarchy provides context  
Conventions provide grammar

A developer should be able to infer an unfamiliar location from familiar patterns.

Avoid names that communicate little beyond the existence of their contents.

```text
common
misc
helpers
utils
other
stuff
```

Prefer names that explain why something exists and where it belongs.

**Let the structure of software express the structure of thought behind it.**

---

## 05 — Containment is not dependency

A directory tree represents ownership.

A dependency graph represents relationships.

Do not force one to represent the other.

```text
payment
├── contract
├── implementation
└── test
```

Implementation depends on contract  
Tests depend on contract  
Behavioral tests exercise implementation through contract

Neither tests nor implementation need to contain the other.

A hierarchy cannot faithfully represent every dependency relationship without duplication, indirection or loss of information.

Shared responsibilities belong under their smallest meaningful common owner.

Dependencies should remain explicit regardless of physical proximity.

**Use hierarchy to communicate belonging. Use contracts to communicate dependency.**

---

## 06 — Local complexity, explicit boundaries

Complexity cannot always be eliminated.

Its reach can be limited.

An internally complex component can remain externally simple when its contract communicates everything necessary to use it correctly.

A developer working outside a component should not need to understand its implementation.

A developer working inside a component should not need to understand the entire system.

```text
payment
├── authorization
├── settlement
├── refund
└── reconciliation
```

Dividing a Big Ball of Mud into smaller components does not necessarily improve architecture.

Unrestricted dependencies produce smaller balls of mud connected into a larger one.

Boundaries must constrain what crosses them.

A boundary without enforcement is a convention.

**Complexity should remain the responsibility of the component that owns it.**

---

## 07 — Context locality

Information required to perform a task should be concentrated within a predictable boundary.

Consider a change to refund eligibility.

### Distributed context

```text
src/
    services/payment/refund
    validators/refund
    interfaces/payment

tests/
    unit/validators/refund
    integration/payment

docs/
    services/payment

requirements/
    financial/refund
```

### Localized context

```text
payment
└── refund
    └── eligibility
        ├── contract
        ├── implementation
        ├── test
        └── doc
```

The developer should spend time understanding refund eligibility, not discovering where the organization decided to store information about it.

Proximity alone is insufficient.

Putting everything in one directory eliminates distance while destroying meaningful distinctions.

Context locality requires both proximity and relevance.

**Bring necessary information closer. Keep unnecessary information out of sight.**

---

## 08 — Progressive disclosure

Information overflow is an insidious source of difficulty.

Every irrelevant detail competes for the same cognitive resources as a relevant one.

Expose information in the order it becomes necessary.

Intent before mechanism  
Contract before implementation  
Usage before internals  
Local relationships before global relationships  
General behavior before exceptions

A developer should be able to use a component without understanding its implementation.

Understand its implementation without understanding its history.

Investigate its history without navigating unrelated decisions.

Additional information should remain accessible without becoming mandatory.

**Make knowledge available without making it a prerequisite.**

---

## 09 — Self-correcting navigation

Imagine a developer entirely unfamiliar with the system.

No onboarding  
No prior architectural knowledge  
No knowledge of historical decisions  
No colleague available to explain where things belong

Give them a single task.

Connect two dots.

The structure of the system should help them determine:

Where to begin  
What to read  
What to change  
What must remain unchanged  
How to verify the result  
When the task is complete

Every navigation decision should reduce uncertainty.

Every wrong decision should be inexpensive to recognize and reverse.

A developer looking in the wrong place should find enough information to understand why it is wrong.

A developer looking in the right place should find enough information to proceed.

The system should reward correct assumptions and expose incorrect ones early.

**Understanding the entire system should never be the admission price for a local change.**

---

## 10 — Decomposition has a cost

Every abstraction introduces another concept.

Every file introduces another navigation step.

Every directory introduces another classification decision.

Every interface introduces another contract.

Every dependency introduces another assumption.

Decomposition is not free.

```text
payment
└── refund
    └── implementation
        └── functions
            └── public
                └── synchronous
                    └── validation
                        └── eligibility
```

A perfectly classified artifact can still be difficult to find.

Excessive decomposition replaces the difficulty of understanding a responsibility with the difficulty of reconstructing it.

Introduce a boundary when it reduces the total cost of understanding and changing the system.

Remove a boundary when understanding it costs more than understanding what it separates.

**Stop decomposing when decomposition increases required context.**

---

## 11 — Optimize for change

Software exists in time.

Its architecture must accommodate not only what the system is, but what people will need to do with it.

A dependency is a relationship through which change may propagate.

The cost of a change extends beyond the lines modified.

It includes discovering affected components, understanding their assumptions, preserving their guarantees and verifying their behavior.

A small change can require extensive knowledge.

A large change can remain entirely local.

The number of modified lines tells us little about the intellectual cost of either.

Design around the changes the system is expected to undergo.

Responsibilities that frequently change together may belong together.

Responsibilities that evolve independently should be able to do so without coordination.

**Minimize the reach of change, not merely its size.**

---

## 12 — Measure simplicity through human tasks

Simplicity is not the absence of structure.

It is not the absence of abstraction, dependencies, directories or files.

It is not achieved by minimizing any of them independently.

Consider instead the developer performing a task.

How much must they know before beginning?

How much must they discover while working?

How much unrelated information must they examine?

How many assumptions must they maintain simultaneously?

How far can a mistake propagate?

How quickly can they recognize and correct it?

How confidently can they determine that the task is complete?

An architecture that improves these conditions serves its purpose regardless of its internal sophistication.

**The unit of architectural optimization is neither the file, the module nor the dependency. It is the human task.**

---

# The principle of simplicity

We do not expect a computer to load its entire persistent storage into working memory to perform a single operation.

We should not expect a human to do the intellectual equivalent.

A system may contain millions of lines, thousands of components and decades of accumulated decisions.

A developer performing a local task should be able to remain unaware of most of them.

The complexity of the whole need not become the burden of the individual.

**A simple architecture minimizes the amount of system knowledge required to perform a task correctly.**
