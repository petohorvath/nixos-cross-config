# Changelog

## Unreleased

### Added

- Optional `flakeModules.default` for flake-parts consumers, with shared registrations and a lazy default collection from the consumer's `nixosConfigurations`. It provides `nixosModules.crossConfig` for explicit node imports, retaining caller-owned construction, per-node identities, receiver-supplied `lib`, and direct access through `flake-module.nix`.
- `nixosModules.default` as the primary consumer interface, with required node identity, lazy node collection, and composable allowed-path options. Keep `lib.mkModule` as a compatibility adapter and retain plain-import access to both interfaces.
- Root development shells for x86_64 Linux and aarch64 Linux, with direnv activation and tools from the selected nixpkgs revision.
- Root formatting for Nix, Markdown, YAML, and JSON, plus statix, deadnix, and workflow checks.
- A shared-policy CI caller, contributor guidance, release rules, and an MIT license for original code.

### Changed

- Isolate `nix-unit` and `treefmt-nix` in `dev/_inputs/flake.nix` through `partitions.dev.extraInputsFlake` so consumers no longer lock or fetch development inputs.
- **Breaking:** require each node's `crossConfig.name` to be a key of its own `crossConfig.nodeConfigurations`. Its assertions fail otherwise.
- **Breaking:** fail assertions when nodes disagree on shared settings, instead of dropping contributions silently. A node with allowed paths compares the identity, normalized paths, and collection names of every node in its collection with its own; a node without paths compares only the receivers it targets. A contribution to a collection entry that does not import the module now fails the sender's assertions. Such entries remain allowed otherwise.
- **Breaking:** rename `crossConfig.nodeCollection` to `crossConfig.nodeConfigurations` at NixOS and flake-parts scope.
- **Breaking:** rename the outgoing option `crossConfig.nodes` to `crossConfig.contributions`, so `nodes` no longer names both the node collection and the contributions a sender supplies. The `lib.mkModule` argument `nodes` is unchanged.
- **Breaking:** reject allowed paths rooted at `crossConfig` or `_module` through both interfaces; nested attributes and tags with these names remain supported. Validate required settings and nonempty string-segment paths, and normalize duplicate registrations so contributions arrive once.
- **Breaking:** reject overlapping allowed paths, where one path starts with another complete registered path. Contributions to such a collection previously failed with `expected a list but found a set`; the registrations now fail with an error that names both paths.
- Explain usage with a complete README example and move detailed behavior to a separate API reference.
- Return `mkFlake` directly from the root flake, with public module and library exports declared there. Keep shell, formatter, treefmt, and check assembly configuration in a `dev` partition, preserving root development commands and `.envrc`.
- **Breaking:** select tools, fixtures, checks, and examples through one root `nixpkgs` input; remove stable/unstable labels from focused fixtures and root check names. Test runners still accept `nixpkgs` explicitly. Root `nix flake check` validates the selected revision. Native input overrides select another revision for the complete root check interface without changing the committed default.
- Keep explicit `systems` bindings and public flake outputs, preserving the default nixpkgs revision in the root lock.
- Run named value comparisons, expected errors, native recursion cases, and diagnostic message assertions through one native nix-unit collection.
- **Breaking (development interface):** replace separate evaluation, diagnostic, and value-cycle check outputs with `checks.<system>.tests`. The development shell provides nix-unit for focused runs, including all assertions for each selected test. Rename the collection loader from `dev/fixtures.nix` to `tests/entrypoint.nix` and remove its separate `tests` and `failures` trees. Rejection tests now require the intended error message as well as its type.
- **Breaking (development interface):** split the test collection into unit and integration suites. Run both through nix-unit's flake-parts module, from a new `nix-unit` input that follows the root `nixpkgs`. Consumers lock this input too, without a second nixpkgs; `inputs.crossConfig.inputs.nix-unit.follows = "";` drops it. Replace `checks.<system>.tests` with `checks.<system>.nix-unit`, and `nix-unit tests/entrypoint.nix --attr <suite-or-test>` with `nix-unit --flake .#tests.systems.<system>.<kind>.<suite>`, adding `--attr <test>` for one test. The flake gains the `tests` output. Suite attributes take their file names, such as `flake-module` and `nixos.module`. Every suite imports the code from source, and a new `flake-outputs` suite checks that the flake exports the same library and modules, so the `plainImports` suite and the `flake-module.plainImport` tests are removed. The `flakeParts` argument of `examples/flake-parts.nix` becomes `flake-parts`.
- **Breaking (CI statuses):** call shared policy `v0.6` through the minor-series tag, with no caller inputs; the policy's default systems are `x86_64-linux` and `aarch64-linux`. The policy checks inputs, public outputs, the development shell, and the formatter. It also evaluates every root output and builds the `checks` entries with the locked, stable, and unstable nixpkgs revisions. Formatting and lint stay in project-owned root checks.
- Format and lint through [treefmt-nix](https://github.com/numtide/treefmt-nix), from a new `treefmt-nix` input that follows the root `nixpkgs`. Consumers' lock files take the input on their next update, without a second nixpkgs; `inputs.crossConfig.inputs.treefmt-nix.follows = "";` drops it. `dev/treefmt.nix` replaces the `cross-config-fmt` wrapper, `dev/treefmt.toml`, and `.prettierrc.json`. `nix fmt` runs nixfmt, deadnix, actionlint, and Prettier with its default settings, and no longer formats `.envrc` with shfmt. `checks.<system>.treefmt` replaces `checks.<system>.formatting`, and `checks.<system>.lint` runs statix only. The development shell provides the formatter as `treefmt` instead of `cross-config-fmt`.

### Removed

- **Breaking (development interface):** the redundant `packages.<system>.cross-config-fmt` output. The formatter remains available through `formatter.<system>`, `nix fmt`, and the default development shell.
- **Breaking:** plain-export access through `(import ./flake.nix).outputs { }`. Use direct module paths and `(import ./lib).mkModule`; the small constructor moves from `nixos/mk-module.nix` into `lib/default.nix`.
- **Breaking (development interface):** root `lib.tests`, `lib.failures`, and example `nixosConfigurations`. nix-unit loads suites from `tests/entrypoint.nix`; raw scenarios become private fixtures and examples remain covered by the tests.
- The separate `dev/flake.nix` and its lockfile, the benchmark suite, and Python, Ruff, and GNU time development tooling.
- Completed implementation plans and separate review, research, and validation logs; retain current design explanations and architectural decisions.
- **Breaking:** the root `nixpkgs-unstable` input. Compatibility revisions are supplied through native root input overrides.

### Fixed

- Evaluate receivers in time linear in the allowed paths below one submodule option. Destination inspection nested once per path, so four such paths took tens of seconds and five could exhaust memory ([#53](https://github.com/petohorvath/nixos-cross-config/issues/53)).

### Migration

Rename `crossConfig.nodeCollection` to `crossConfig.nodeConfigurations` in NixOS modules and flake-parts settings. Update reads of that option as well as assignments. The old name is no longer declared. The `lib.mkModule` argument `nodes` is unchanged.

Rename outgoing `crossConfig.nodes` definitions to `crossConfig.contributions`, including assignments wrapped in `lib.mkIf`, `lib.mkMerge`, or priority functions and reads of the option. For example, replace `crossConfig.nodes.proxy.services.nginx.virtualHosts` with `crossConfig.contributions.proxy.services.nginx.virtualHosts`. The old name is no longer declared, and allowed paths rooted at `crossConfig` remain reserved.

Replace references to `packages.<system>.cross-config-fmt` with `formatter.<system>`. For example, replace `nix build .#cross-config-fmt` with `nix build .#formatter.x86_64-linux` on x86_64 Linux. Use root `nix fmt --no-update-lock-file` to format the project, or `treefmt` inside `nix develop`.

For focused tests, replace raw `failures.<fixture>` evaluations and old `dev/fixtures.nix` or `dev/tests.nix` paths with `nix-unit tests/entrypoint.nix --attr <suite-or-test>` inside the development shell. For example, use `nix-unit tests/entrypoint.nix --attr merging.testHosts` or `nix-unit tests/entrypoint.nix --attr merging.testRejectsLocalConflict`. Each selected case includes its expected value or error and required message fragments. `tests/entrypoint.nix` is the collection loader; its definitions alone do not execute assertions. Root `nix flake check --no-update-lock-file --print-build-logs` remains the complete validation command. See [focused checks](docs/development.md#focused-checks) for exact-revision commands.

Replace plain-export access through `(import ./flake.nix).outputs { }` with direct entry points relative to the library checkout:

| Previous export        | Direct entry point                            |
| ---------------------- | --------------------------------------------- |
| `nixosModules.default` | `./nixos/module.nix` in NixOS `imports`       |
| `flakeModules.default` | `./flake-module.nix` in flake-parts `imports` |
| `lib.mkModule`         | `(import ./lib).mkModule`                     |

Flake consumers keep the same module and constructor exports. The library no longer exports example nodes; run `nix-unit tests/entrypoint.nix --attr example` and `nix-unit tests/entrypoint.nix --attr flakeModule.example` or construct nodes from the files in `examples/`.

Flake-parts consumers can opt into `flakeModules.default`, move shared registrations to flake-level `crossConfig.optionPaths`, and import `config.flake.nixosModules.crossConfig` in each node. Keep node identities and outgoing contributions at NixOS scope. Set flake-level `crossConfig.nodeConfigurations` for subsets or guests outside `nixosConfigurations`. Extend shared lists at flake scope; ordinary node-level definitions replace the adapter's `mkDefault` settings. This adapter is additive and requires no migration for standalone or constructor consumers. See the [flake-parts guide](docs/flake-parts.md).

Replace `crossConfig.lib.mkModule { inherit name nodes optionPaths; }` in a node's imports with `crossConfig.nixosModules.default`. Set `crossConfig.name = name`, `crossConfig.nodeConfigurations = nodes`, and `crossConfig.optionPaths = optionPaths` through ordinary modules. The constructor remains available for incremental migration; both interfaces use outgoing `crossConfig.contributions`.

Share the collection and registrations through common imported settings modules. Path lists follow normal priorities and merge before deduplication. Supply `[ ]` explicitly when no contributions are allowed. Registrations must be independent of receiving configuration; register service destinations unconditionally and condition contributions instead. See the [API reference](docs/api.md#allowed-option-paths) for literal segments, normalization, and dependency limits.

Include every node in its own collection; a collection that omits the evaluating node now fails its assertions. Give all participants the same collection names, `crossConfig.optionPaths` set, and identities that match their collection keys. Remove contributions to collection entries that do not import the module, or import the module there. The new assertion messages name both nodes and list the differences; see [shared settings agreement](docs/api.md#shared-settings-agreement).

Move any destination rooted at `crossConfig` or `_module` beneath an ordinary receiving namespace and update its registrations and contributors. This restriction applies even through the compatibility adapter and to unused paths. Nested names are unaffected. The new export is additive, but the destination restriction is a breaking public-contract change; after an initial release, a 0.x release containing it requires a minor version bump.

Remove overlapping registrations so that no allowed path starts with another. Keep the path that names the receiving option, or replace a namespace path with the separate option paths below it.

Replace `nix develop ./dev` with root `nix develop`, and run root `nix fmt --no-update-lock-file` instead of formatting from `dev/`. The separate development flake has been removed. Root `nix flake check --no-update-lock-file` validates the committed `nixpkgs` default. For another exact selection, set `NIXPKGS_REV` to its full commit and run:

```bash
nix flake check --override-input nixpkgs "github:NixOS/nixpkgs/$NIXPKGS_REV" \
  --no-write-lock-file --print-build-logs
```

Point root input overrides and `follows` at `nixpkgs`, including overrides previously named `stable`. Remove overrides for the removed `nixpkgs-unstable` input or its older `unstable` name. No compatibility-only input enters consumers' lock graphs.

Replace `checks.<system>.evaluation`, `checks.<system>.diagnostics`, and `checks.<system>.value-cycle` with `checks.<system>.tests`. Older check names containing `stable` or `unstable` also map to this single target. Select the nixpkgs revision through a native root input override, and select individual behaviors with nix-unit's `--attr` option.

For example, replace `.#checks.x86_64-linux.unstable-diagnostics` with `.#checks.x86_64-linux.tests` and supply the exact unstable revision through `--override-input nixpkgs` and `--no-write-lock-file`.

Policy `v0.6` replaces the required statuses. Replace `Policy / Verify policy version and load shared pins`, `Policy / Compliance (<system>)`, `Policy / Project tests (<system>)`, and `Policy / Compatibility (stable|unstable, <system>)` with `Policy / Check (<system>)` and `Policy / Tests (locked|stable|unstable, <system>)` for both Linux systems in the branch protection of `main`. The project has no VM tests, so the policy runs no `Policy / VM tests` jobs and none are required. Run the policy check locally with `nix run github:petohorvath/nixos-project-policy/v0.6 -- check .`; `--policy-root` and the record checkout are no longer used. See [CI and policy](docs/development.md#ci-and-policy).
