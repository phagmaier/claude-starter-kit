# Isolation and test doubles

Prefer exercising real behavior with small, deterministic inputs. Use a mock, fake, or stub when it isolates something costly, unavailable, nondeterministic, or outside the behavior being checked.

Typical candidates include external APIs, time, randomness, filesystem operations, and selected database interactions. A test database or in-memory fake may provide more faithful coverage than a mocked query, depending on the contract.

Choose based on what the test must detect, rather than a blanket rule about whether a dependency is owned by the project. Mocking every internal collaborator often locks tests to the implementation and can leave the actual integration untested.

Assert what the system does with a dependency's response, including relevant failures. A test that configures a mock to return a value and only confirms that same mock returns it does not test production behavior.

Use the project's existing injection points or fixtures. Introduce a small explicit boundary when justified by the design and test needs. Avoid building a general mocking framework or restructuring unrelated production code to make a trivial test convenient.

When a fake can drift from a real service, add appropriate contract or integration coverage if that risk matters. State any remaining integration gap rather than treating mocked success as proof of live-service compatibility.
