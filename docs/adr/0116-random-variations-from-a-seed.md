# 0116. Random variations from a seed

- Status: Accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Generators of variations (0107) will include random ones, such as cameras at random places around a target, which datasets use to see objects from views nobody chose. A dataset that cannot be made again cannot be checked or fixed, and a run that went wrong cannot be repeated to find out why.

## Decision

Every random choice in syren comes from a seed. A caller may give one. When none is given, one is drawn, and it is used for the whole render. Every record (0110) of that render holds the seed, so the same scene, request and seed give the same shots again.

Each random generator takes its numbers only from a generator made from that seed, never from a shared or global one, so that generators added later cannot change the shots of another.

## Consequences

Any random render can be repeated from its records. Changing how a generator draws its numbers changes the shots of a seed, so such a change is named in the change log.
