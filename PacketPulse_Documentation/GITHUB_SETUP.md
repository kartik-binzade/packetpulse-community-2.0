# Historical GitHub Setup Note — Superseded

**Status:** Historical proposal only; not an active setup instruction.

The separate `packetpulse-community/packetpulse-docs` repository proposal below predates the current documentation structure. PacketPulse documentation is now maintained in the existing repository:

- **Current planning/documentation repository:** [kartik-binzade/packetpulse-community-2.0](https://github.com/kartik-binzade/packetpulse-community-2.0), branch `main`.
- **Application implementation repository:** [packetpulse-community/packetpulse-site](https://github.com/packetpulse-community/packetpulse-site), maintained separately.

Do not create or migrate to `packetpulse-docs`, add a new remote, or push documentation into the application repository based on the historical proposal below. Any future repository-boundary change requires an explicit Product Owner decision.

## Historical proposal (retained for provenance; do not execute)

**Suggested repository at the time:** `packetpulse-community/packetpulse-docs`  
**Suggested visibility at the time:** private or public to be chosen with the organisation owner.

The earlier note recorded that the connected account could read `packetpulse-community/packetpulse-site` but could not push (`push:false`) or administer (`admin:false`), and that repository creation was not exposed by the connected GitHub action set.

The proposed steps at that time were:

1. Create `packetpulse-docs` under the PacketPulse organisation.
2. Grant the connected GitHub user/app write permission to the new repository.
3. From that directory run the following commands:

```bash
git remote add origin https://github.com/packetpulse-community/packetpulse-docs.git
git push -u origin main
```

4. Add a README link from the product repository only if the team wants it.

These steps are retained as historical context only. They do not describe the current repository arrangement.
