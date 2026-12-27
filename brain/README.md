# brain/ — shared knowledge

Everything every agent should know lives here, once: company/product facts,
terminology, policies, links to source systems, and standing context.

Rules:

- One fact, one place. If two agents need it, it belongs here, not copied
  into both specs.
- Keep it lean. Every line is read often and costs context. Delete what is
  stale; link to sources instead of pasting them.
- No secrets, credentials, or personal data. Reference where they live,
  never their values.
- Changes here affect all agents: propose, get approval, then commit.

Suggested files (create only what you need):

- `facts.md` — what we do, who for, key numbers and dates
- `glossary.md` — terms and what they mean here
- `policies.md` — standing policies agents must respect
- `sources.md` — where truth lives (systems, docs, dashboards)
