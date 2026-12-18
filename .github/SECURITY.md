# Security policy

Gatekeeper sits between AI agents and your system, so bypasses matter. Examples of security issues:

- a request that should be denied by a rule or the emergency stop but is allowed;
- a high or critical risk action approved by a rule that does not opt in to risky matches;
- an error, timeout or malformed payload that results in approval;
- a way for an agent to change Gatekeeper's rules, settings or hooks without the user.

Please report these privately through GitHub's **Report a vulnerability** button on the Security tab of this
repository rather than in a public issue. Include the agent, its version, the payload or command, and what Gatekeeper
decided. We aim to reply within a week.

Rule-matching surprises that do not bypass a deny rule or the risk guard (for example, a pattern that matches less
than you expected) are ordinary bugs and can be filed as issues.
