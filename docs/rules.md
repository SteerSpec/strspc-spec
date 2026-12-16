# Platform rules

[Back to the README](../README.md)

The table describes `develop`, so it is ahead of the latest release: STRSPC-004 is Implemented
there and still Published in the tagged [`rules/STRSPC.json`](https://github.com/SteerSpec/strspc-spec/blob/v1.2.0/rules/STRSPC.json).

| ID | Topic | Rule | State |
| -- | ----- | ---- | ----- |
| STRSPC-001 | **Tier direction** | Dependencies point downward only: rules → manager → CLI / cloud | Published |
| STRSPC-002 | **Release order** | Releases land upstream first, each consumer pinning a released version | Published |
| STRSPC-003 | **Realm ownership** | Every repository that ships platform code or rules owns a realm; non-core realms depend on core | Published |
| STRSPC-004 | **CI validation** | Every realm-owning repository's CI validates its realm and lifecycle per PR | Implemented (Published in v1.2.0) |
| STRSPC-005 | **Rule immutability** | Published and Implemented rules are never edited, only superseded | Implemented |
| STRSPC-006 | **Logic placement** | Rule logic lives in strspc-manager; CLI and cloud only present its results | Published |
| STRSPC-007 | **Required evaluation** | CI fails a same-repository PR that the evaluator named in the base revision's configuration did not judge | Draft |

These are summaries; [`rules/STRSPC.json`](https://github.com/SteerSpec/strspc-spec/blob/c15ce48f2120e2a1e712a8a472814c5044d212c7/rules/STRSPC.json) holds the normative text. `strspc diff` runs in [CI](https://github.com/SteerSpec/strspc-spec/blob/c15ce48f2120e2a1e712a8a472814c5044d212c7/.github/workflows/ci.yml) and checks that Published and Implemented rules are not edited (STRSPC-005). The org `strspc-gate`
ruleset runs realm validation and the lifecycle diff on each pull request of every realm-owning
repository (STRSPC-004). No CI check covers tier direction, release order or logic placement across repositories yet ([`ci.yml`](https://github.com/SteerSpec/strspc-spec/blob/c15ce48f2120e2a1e712a8a472814c5044d212c7/.github/workflows/ci.yml)).
