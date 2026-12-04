# Retroactive DCO attestations

The 2026-12-01 audit identified 26 commits missing a sign-off among the 28 reachable from the published branches `main` and `develop` and the tags `v1.0.0-rc.1` and `v1.0.0-rc.2`. The inventory includes both merge commits. Entries are grouped by recorded author email.

## How to sign

Review each commit in your section and the [Developer Certificate of Origin 1.1](https://developercertificate.org/). Check only the contributions you can personally certify. To adopt your declaration, replace the name and date placeholders, then commit your edits yourself using `git commit -s` with your own Git name and email. Unchecked entries remain pending.

## Rayan Gustavo / Rayan Lima

Recorded author email: `rayang@cpqd.com.br`

- [x] `44669d8bd956c444c634f678f6c9ff8a7ff4dc07` — feat: initial public release of Hyperledger Besu On-Chain Permissioning Plugin (recorded as Rayan Gustavo)
- [x] `84e8f8fec8d38a02d9f063403a4c2f98f4a43fe7` — docs: translate test tools, scripts, guides, and scenario configs to English (recorded as Rayan Gustavo)
- [x] `52a951589bb67a075d8c6f1737749ec6d1633cf8` — fix: replace internal Besu crypto algorithms import with BouncyCastle KeccakDigest (recorded as Rayan Gustavo)
- [x] `813cbe039640500756e509b4b9264ad95ec424e1` — refactor: purge internal branding and update test class naming (recorded as Rayan Gustavo)
- [x] `0128b3d8649d5140fe7a8f3b1264760307c5dfdd` — docs: translate Hyperledger Caliper readme and runner scripts to English (recorded as Rayan Gustavo)
- [x] `860530447a5b48c285000f13bc24ec47aa1ccd4d` — refactor: translate scenario JSON keys to English and update orchestrator (recorded as Rayan Gustavo)
- [x] `e0ba03f57d92c7b974ea408db8eafa87a6b8d523` — docs: translate helper scripts, monitoring docs, postman collection, and stress test to English (recorded as Rayan Gustavo)
- [x] `0bd8efa11a82452c8aacb26f53e4669a83035e40` — docs: translate testbench framework, reporting, scenarios, and test logs to English (recorded as Rayan Gustavo)
- [x] `a45d34ed00edd4f30ea5db9b0bf7e4a0eff0ad3e` — build: relocate shadow dependencies and update shadow plugin for Java 21 support (recorded as Rayan Gustavo)
- [x] `ff73efc4731bedd9fb3f2eff195bf15549458763` — fix(core): optimize fail-close cache lookup performance and enhance service retrieval errors (recorded as Rayan Gustavo)
- [x] `6c950c5cc57b953e908fc3ec77bb769381b3ed98` — test(testbench): add integration property filter to enable out-of-the-box build (recorded as Rayan Gustavo)
- [x] `2e79b4391b08de245b8206cf1190f6294e18e14a` — sec: update security vulnerability contact email and annotate test key vectors (recorded as Rayan Gustavo)
- [x] `9a2774d20641437cd583bb4258866a176896946b` — docs: translate test reporting strings to English and fix multiline string formatting (recorded as Rayan Gustavo)
- [x] `0e5c8f03d0bc4823f793a83140517a1f7a16559b` — ci: add GitHub Actions workflow and pull request template (recorded as Rayan Gustavo)
- [x] `6cb43f01ea31b8c12091cd6c5fd1fd9336d15efd` — docs: prepare initial public release and update readme (recorded as Rayan Gustavo)
- [x] `8920e94ae6b45613ff02f1d0f2c3c73d5e2fc914` — fix(core): enhance Besu multi-version compatibility and optimize Tuweni dependencies (recorded as Rayan Gustavo)
- [x] `8031340d782812e2956cdbc28a52938b8c5ab705` — chore: bump version to 1.0.0-rc.1 (recorded as Rayan Gustavo)
- [x] `f136879a08874d77250836cf74ca6d523c132ea3` — chore: bump version to 1.0.0-rc.2 (recorded as Rayan Gustavo)
- [x] `828f47076ccd1b587649a04080d975d62ec61f65` — Merge branch 'main' into develop (recorded as Rayan Lima)
- [x] `a5373b891555d4e56ffa38b4c869117a27b51753` — style: apply spotless code formatting (recorded as Rayan Gustavo)
- [x] `7be7d570ab4634d347864db5899cd2a9beb131e7` — Merge pull request #13 from RBBNet/develop (recorded as Rayan Lima)

**Declaration**

> I, Rayan Lima, recorded in Git as Rayan Gustavo and Rayan Lima, certify under the Developer Certificate of Origin 1.1 that I had the right to submit my contributions in the 21 commits checked above under Apache-2.0. By signing off on the commit containing this declaration, I apply my sign-off retroactively to those contributions.

## rfialho-cpqd

Recorded author email: `rfialho@cpqd.com.br`

- [x] `2c7b08adceef932d0d4f18159357f9de607a8293` — fix(node): permit only fixed nodes until the node first reaches sync (#11)
- [x] `93ce5e2ed2f9d60ecf20ccadeb2f23cafa8dd553` — fix(tx): permit a transaction only on an exact ABI bool true (#9) (#12)

**Declaration template**

> I, Rafael Fialho Pinto Coelho, certify under the Developer Certificate of Origin 1.1 that I have the right to submit my contributions identified by the SHAs I checked above. I apply my sign-off to those contributions on 2026-12-01.

## Gladstone Moises Arantes Junior

Recorded author email: `glads@bndes.gov.br`

- [x] `18eceaee7ea54690977ac5e102234af3a0887166` — fix(config): abort startup on missing or invalid configuration (#7)
- [x] `1bfb9ee77d39419b8491f840fcd968867a98e267` — fix(metrics): besu_ prefix and stable, documented counter names (#6)
- [x] `983fcd8762ef829c1b4b7f8bc3ed8772036067de` — fix(core): query the Ingress contracts directly (new nodes can join existing networks) (#5)

**Declaration template**

> I, Gladstone Moises Arantes Junior, certify under the Developer Certificate of Origin 1.1 that I have the right to submit my contributions identified by the SHAs I checked above. I apply my sign-off to those contributions on 2026-12-01.
