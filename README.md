# KANNYJOHN Platform

Public developer-facing contracts and integration guidance for KANNYJOHN.

## Scope

This repository is the public developer ecosystem. It may contain reviewed API specifications, event schemas, SDKs, integration examples, and documentation. Proprietary orchestration, identity assets, voice samples, production configuration, credentials, private business logic, and customer data belong outside this repository.

## Repository model

- `kannyjohn-platform` (this repository): public contracts and approved developer materials.
- `kannyjohn-platform-enterprise`: private proprietary implementation and operational control plane.

The two repositories are not automatically synchronised. Every public release requires an explicit security, privacy, intellectual-property, and licence review.

## Current status

The public contracts are an early draft. No production API or compatibility guarantee exists yet. The private platform is not yet connected to TikTok and cannot start a LIVE broadcast.

## Contents

- `docs/architecture.md`: public/private boundary and integration principles.
- `docs/live-events.md`: draft LIVE event vocabulary.
- `schemas/live-session-event.schema.json`: draft event envelope.

## Security

Never publish API keys, stream keys, passwords, voice samples, identity reference images, personal data, or production logs. Report suspected vulnerabilities privately through GitHub's repository security reporting where enabled.

## Licence

The `LICENSE` file in this public repository grants the MIT licence for the contents of this repository, subject to its terms. This licence does not grant rights to code, assets, trademarks, voice or identity materials, or other intellectual property held only in the private enterprise repository or owned separately. Public visibility alone does not grant rights beyond the applicable licence.
