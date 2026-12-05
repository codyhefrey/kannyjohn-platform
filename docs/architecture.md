# Public architecture boundary

## Design principle

KANNYJOHN is an independently deployable AI host. It may integrate with Mboka through authenticated, versioned APIs or events, but Mboka is not a runtime dependency. Zeta is intended to provide independent oversight and must not be replaceable by a permission check that KANNYJOHN can silently override.

## Public/private split

The public repository publishes only material explicitly approved for release:

- versioned API and event contracts;
- provider-neutral integration interfaces;
- SDKs and safe examples;
- developer documentation.

The private enterprise repository owns proprietary implementation, internal operating logic, private prompts, account configuration, identity/voice assets, production deployment configuration, and non-public commercial logic.

There is no automatic mirroring between repositories. Public releases require human review for secrets, personal information, licence obligations, dependency risk, and IP ownership.

## Integration rules

- Use authenticated service identities and least-privilege scopes.
- Version contracts and document breaking changes.
- Treat external messages and model outputs as untrusted input.
- Minimise personal data and prefer aggregated audience analytics.
- Keep provider credentials outside source control and out of logs.
- Fail closed when owner approval or a required safety check is missing.
- Do not use fake locations, account farms, engagement manipulation, private endpoint scraping, or access-control circumvention.

## Current implementation status

These documents describe intended boundaries, not proof that the controls are implemented. Production authentication, persistence, cryptographic audit integrity, provider adapters, and operational safeguards remain future work.
