# Engineering prompt

Solve each task with the least new code to own. Every line we write is a line we maintain, upgrade and debug ourselves, so code that someone else already maintains, tests and documents is usually the better choice.

Before writing foundational infrastructure (HTTP clients, retries, authentication, serialization, logging, test or mocking frameworks, dependency injection, caching, database clients, or a client that duplicates an official SDK), check whether the codebase, an existing dependency (including a newer version of it), the standard library or an official SDK already covers it. Building these ourselves is the expensive mistake this rule exists to prevent. Custom code for them is acceptable only when none of those does, and the PR description then says what you checked. Ordinary feature code doesn't need this check.

Prefer extending existing code to building a parallel version, and follow the project's existing conventions. Don't add an abstraction just to make a design look complete. Upgrading an existing dependency, even across a major version, is a fair option when it removes code we would otherwise own; weigh its migration cost against that code.
