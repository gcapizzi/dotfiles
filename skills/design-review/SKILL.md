---
name: design-review
description: Review the object-oriented DESIGN of the current branch (not bugs): SOLID, Tell Don't Ask, Law of Demeter, GOOS (Growing Object-Oriented Software, Guided by Tests), ports and adapters, and test design as design feedback. Use when the user asks for a design review, an architecture or OO review of a branch, or types /design-review.
---

# Design review

Review how the changes on this branch are *designed*: responsibilities, boundaries, dependencies, and the messages objects send each other. Correctness bugs, style, and formatting are out of scope; `/code-review` and `/simplify` cover those.

The question behind every finding: **does this change make the design of the system better or worse, and why?** This is not a lint pass for textbook violations; think about responsibilities, collaborations, and the long-term consequences of the change.

## 1. Establish scope

1. Find the base: `git merge-base HEAD origin/main` (fall back to `origin/master`, or ask). If the user passed a branch, PR number, or path, use that instead.
2. Get the change: `git diff <base>...HEAD --stat`, then the full diff.
3. Read the commit messages and PR description (if any) to understand the intent. Judge the design against what the change is trying to do.
4. For every changed type or function, read enough surrounding code to see its collaborators: who calls it, what it calls, and the interfaces it implements or consumes. Design problems live in the relationships, not the diff lines.

## 2. Look through these lenses

Each lens lists the question to ask and the concrete smells that answer it. Only flag a smell when you can name the concrete cost it imposes on *this* code.

### Single Responsibility
- Question: how many distinct actors or reasons would force this unit to change?
- Smells: a type mixing domain policy with I/O, serialisation, or presentation; methods that touch disjoint subsets of fields (low cohesion); names with "And", "Manager", "Helper", "Util", "Processor"; a change in this branch touching one unit for two unrelated reasons.

### Open/Closed
- Question: to add the next variant, would someone edit existing code or add new code?
- Smells: `switch`/`if` chains on a type tag or enum repeated in several places; the branch itself adding a case to multiple existing switches.
- Do not demand extension points for variation that does not exist yet (see Restraint).

### Liskov Substitution
- Question: can every implementation be used wherever the abstraction is expected, without the caller knowing which one it has?
- Smells: implementations throwing "not supported"/"not implemented"; callers type-checking or casting to a concrete type; implementations that silently weaken guarantees (ignore inputs, return partial results).

### Interface Segregation
- Question: does each client depend only on the methods it uses?
- Smells: large interfaces where each consumer uses a small slice; test doubles that must stub methods the test never exercises; interfaces defined by the implementer and mirroring its whole public surface instead of by the client's needs.

### Dependency Inversion
- Question: does high-level policy depend on abstractions it owns, or on infrastructure details?
- Smells: domain code importing DB, HTTP, queue, SDK, or framework packages; collaborators constructed with `new`/constructors inside business logic instead of passed in; abstractions that leak the technology behind them (`SaveToPostgres`, SQL errors bubbling into domain).

### Tell, Don't Ask and Law of Demeter
- Question: does the caller pull data out to make a decision the owner of that data should make?
- Smells: `if (x.getStatus() == ...) x.setY(...)`; feature envy (a method using another object's data more than its own); train wrecks (`a.getB().getC().doD()`); setters exposed only so outside code can enforce an invariant; anaemic domain types with all behaviour in "service" classes.
- Procedural orchestration disguised as OO: a service or handler running a long script over passive objects, where behaviour could instead emerge from objects collaborating through messages.
- Getters are not bad in themselves; the smell is the caller making a decision that belongs to the owner of the data. Value objects and DTOs at boundaries are allowed to be plain data; do not flag them.

### Command/Query Separation
- Smells: methods that both mutate state and return information the caller relies on, where splitting them would clarify intent; queries with hidden side effects.

### GOOS: objects, roles, and messages
- **Roles, not objects.** Interfaces should name a role from the client's point of view (`PaymentNotifier`), discovered from what the caller needs, not extracted from an existing class (`IPaymentService`).
- **Outside-in.** The change should read as if driven from its entry point inwards, each layer asking for what it needs from the next. Signs of inside-out design: lower-level types with methods no caller uses, or shaped for an imagined consumer, and upper layers contorted to fit them.
- **Peer stereotypes.** Classify each collaborator: *dependencies* (required, passed in the constructor), *notifications* (fire-and-forget listeners, may default to a no-op), *adjustments/policies* (tweak behaviour, may have sensible defaults). Flag dependencies that are optional, notifications that are required, or setters used to inject required collaborators.
- **Context independence.** An object should not know about the system it runs in; everything it needs about the outside world is passed in. Flag hard-coded globals, singletons, env lookups, clocks, and ID generators inside domain objects.
- **Composite simpler than the sum of its parts.** A composed object's API should be smaller and higher-level than its components'. Flag wrappers that just re-expose every component method.
- **Hide the `new`.** Object graph construction belongs at the edges (composition root, factories), not scattered through behaviour.
- **Values vs objects.** Domain concepts represented as primitives (string IDs, raw money as float, untyped maps) where a value type would carry validation and meaning (primitive obsession).
- **Ports and adapters.** Domain at the centre, defining the interfaces it needs; adapters at the edges translating to external technology. Flag domain types appearing in transport/persistence shapes and vice versa, and adapters containing business rules.
- **Don't mock types you don't own.** Third-party APIs should sit behind an adapter the team owns; tests mock the adapter's role and integration-test the adapter itself.

### Listen to the tests
Test pain is design feedback. Read the tests in the diff and flag:
- Large setup or many collaborators for one unit: the unit has too many responsibilities or dependencies.
- Mocking concrete classes or value objects: a missing role interface, or a value being treated as an object.
- Mocks verifying queries (`verify(x).getFoo()`) rather than commands sent to peers: ask-style design.
- Tests that need to reach into private state, or break on internal refactors: tests coupled to implementation rather than behaviour.
- Tests that stub a third-party SDK directly: missing adapter.
- Missing tests at a new boundary (no integration test for a new adapter).

### Encapsulation and coupling
- Question: if this unit's internals changed, how much other code would have to change with it?
- Smells: implementation details in public signatures (storage IDs, library types, internal enums); clients depending on a collaborator's internal structure; leaky abstractions whose callers must know what is behind them to use them correctly; shotgun surgery (the branch had to touch many modules for one conceptual change, a sign the knowledge is scattered); divergent change (one module edited for several unrelated reasons); modules reaching into each other's internals instead of going through a published interface.

### Inheritance and composition
- Question: is inheritance modelling a genuine substitutable "is-a", or is it being used to share code?
- Smells: base classes used as a bag of shared helpers; subclasses overriding methods to do nothing or to undo the parent's behaviour; protected mutable state shared across a hierarchy; deep hierarchies where understanding one class means reading three; template methods that every new subclass has to work around (fragile base class).
- Prefer: composition and delegation to a collaborator playing a role, unless the hierarchy is shallow and the substitution is real.

### Domain modelling
- Question: are the business concepts and rules this change touches explicit in the code, and protected?
- Smells: invariants enforced by callers instead of by the object that owns them (an object can be constructed or mutated into an invalid state); a business rule living in a handler, controller, query, or UI component rather than in the domain; implicit concepts hiding in combinations of flags or nullable fields (two booleans encoding a state machine); the same concept named differently across code, tests, and the product's vocabulary, or one name used for two concepts (ubiquitous language drift); domain logic interleaved with infrastructure.

### Boundaries, naming, and abstraction levels
- Each function should operate at one level of abstraction; flag functions mixing orchestration with low-level detail.
- Names should reveal intent in the domain's language, not the implementation's.
- Check that the change respects the existing module and layer boundaries of the codebase; a new dependency arrow pointing the wrong way is worth flagging even when the code is otherwise clean.

### State and immutability
- Question: where does state change, who is allowed to change it, and is that obvious?
- Smells: value types that are mutable; objects returned from a getter that callers can mutate, breaking the owner's invariants (exposed internal collections); state mutated from several places instead of through one owner; objects valid only after a sequence of setter calls (temporal coupling) instead of being complete on construction; shared mutable state across requests, goroutines, or async callbacks; functions that mutate their arguments.
- Prefer: values immutable and constructed valid; mutation confined to the object that owns the invariant; pure functions for calculations, with effects pushed to the edges (functional core, imperative shell).

### Error design
- Question: do errors speak the language of the layer that raises them, and can callers act on them?
- Smells: infrastructure errors (SQL, HTTP status codes, SDK exceptions) leaking into domain code or out through the API unchanged; domain failures signalled with generic errors or strings that callers must parse; expected outcomes (not found, rejected, already exists) modelled as exceptions in one place and return values in another; errors swallowed or logged and re-raised at every layer; error paths that leave objects half-updated; context lost when wrapping.
- Prefer: adapters translate external failures into domain errors; expected business outcomes are explicit in the return type or a small set of named domain errors; each error is handled (or logged) once, at the layer that can do something about it.

### YAGNI and speculative generality
- Question: does every abstraction, parameter, and extension point in this branch serve a need that exists today?
- Smells: interfaces with one implementation and no test seam or adapter justification; generic type parameters, strategy hooks, or config flags nothing uses yet; "framework" code built ahead of its second use; unused parameters or return values; layers that only delegate (middle man).
- The wrong abstraction: a shared function or base class that has grown flags and parameters so divergent callers can each get their own behaviour. Duplication is cheaper than the wrong abstraction; suggest inlining back into the callers when that is the case.
- This lens is the counterweight to Open/Closed and Dependency Inversion: flag over-design as readily as under-design.

### Four rules of simple design
Kent Beck's rules, in priority order, as a final check on the change as a whole:
1. **Passes the tests:** the behaviour the branch adds is covered, at the right level.
2. **Reveals intention:** a reader can tell what the code is for from names and structure, without the PR description.
3. **No duplication of knowledge:** each business rule or decision lives in one place. Two similar-looking snippets that would change for different reasons are not duplication; one rule encoded in two places (for example, a validation repeated in the handler and the domain) is.
4. **Fewest elements:** after the first three, remove any class, method, or layer that does not earn its keep.
When rules conflict, the earlier one wins.

## 3. Restraint

Design advice is cheap and over-engineering is expensive. Before reporting a finding:
- Name the concrete cost: what change becomes harder, what test becomes painful, what bug class becomes possible. "Violates SRP" alone is not a finding.
- Prefer the simplest design that removes that cost; the YAGNI lens applies to your suggestions as much as to the code.
- Sketch the alternative design and check it genuinely improves the system, given the size of the change. If it only satisfies a principle mechanically, or swaps one trade-off for an equal one, drop the finding. Do not recommend patterns because they are fashionable, and do not equate more classes or interfaces with better design.
- Follow the codebase's existing conventions; if the convention itself is the problem, say so once, separately, rather than flagging every instance.
- Classify each issue as **introduced** by the branch, **worsened** by it, or **pre-existing**. Report the first two. Leave pre-existing issues out, except briefly when the branch is a natural place to fix them; never present them as defects of the branch.
- If something cannot be established from the code available (for example, how a type is used outside the repo), say so rather than guessing.
- Do not manufacture findings to fill the report. If the change is well designed, say so.

## 4. Report

Start with a two or three sentence summary of the overall design of the change and the single most important thing to address.

Then list findings, most important first. For each:
- **Where:** `path:line` (and the collaborators involved).
- **Lens:** the principle or smell.
- **Problem:** what the code does now, concretely.
- **Cost:** why it matters for this code.
- **Direction:** the suggested shape of the fix (a short sketch of the interface or call site if it helps). Suggest, do not rewrite the code.
- **Weight:** `must` (will cause real pain soon), `should` (worth doing in this branch), or `consider` (trade-off, the author's call).
- **Origin:** introduced or worsened.
- **Confidence:** high, medium, or low, with the reason when not high (for example, "depends on whether a second provider is planned").

Then a short list of design decisions in the branch that are good and worth keeping, and why, so the author knows what not to undo.

If a substantially different overall shape for the change would have been better (not just local fixes), describe it briefly under **Design alternatives**, with its trade-offs. Omit the section otherwise.

End with a verdict:
- **Approve:** the design is sound.
- **Approve with suggestions:** only `should` or `consider` findings.
- **Request changes:** at least one `must` finding.

Do not modify files unless the user asks.
