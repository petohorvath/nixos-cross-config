# Repository instructions

Before changing code, documentation, or workflows, read the shared policy linked from [CI and policy](docs/development.md#ci-and-policy), [CONTRIBUTING.md](CONTRIBUTING.md), and [development instructions](docs/development.md).

Validate changes by running the root formatter and flake checks exactly as the [development instructions](docs/development.md#prerequisites) write them; their flags keep the committed `flake.lock` unchanged. Preserve the returned module's receiver-supplied `lib` and access to `mkModule` through a plain Nix import without development inputs. Report validation limits; passing local checks does not authorize a merge.

## Agent skills

Shared agent workflow conventions live in [petohorvath/meta](https://github.com/petohorvath/meta/tree/main/docs/agents) (`meta/docs/agents/` at the devnix-labs workspace root): [issue-tracker.md](https://github.com/petohorvath/meta/blob/main/docs/agents/issue-tracker.md), [triage-labels.md](https://github.com/petohorvath/meta/blob/main/docs/agents/triage-labels.md), and [domain.md](https://github.com/petohorvath/meta/blob/main/docs/agents/domain.md). Repository-specific settings:

- **Issue tracker**: GitHub Issues for `petohorvath/nixos-cross-config`; PRs as a request surface: no.
- **Triage labels**: the five default triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`).
- **Domain docs**: single-context layout with root `GLOSSARY.md` and `docs/adr/`.
