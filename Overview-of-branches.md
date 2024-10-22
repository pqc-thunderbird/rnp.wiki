Active / unmerged:
* [pqc-cli-tests](https://github.com/pqc-thunderbird/rnp/tree/pqc-cli-tests)
  * based on parent's main branch (rebased to upstream main on 2024-09-19)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2221
  * CLI tests for PQC (keygen + sign/enc + vfy/dec roundtrip)
  * fix for v6 PKESK generation
  * prefer PQC subkeys over non-PQC subkeys
* [add-v6-skesk](https://github.com/TJ-91/rnp/tree/add-v6-skesk)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2207 (rebased to upstream main on 2024-09-20)
  * add parsing/generating and processing of v6 SKESK
  * Add `--enable-v6-skesk` CLI option and corresponding `rnp_op_encrypt_enable_skesk_v6()` call
* [feature-subpkt-v4-cert](https://github.com/pqc-thunderbird/rnp/tree/feature-subpkt-v4-cert)
  * No PR to parent project yet
  * Include Features subpacket for v4 certificates (when C-R is enabled) 
  * See #64 
* [update-draft-05](https://github.com/pqc-thunderbird/rnp/tree/update-draft-05)
  * based on `pqc-cli-tests` (30.09.24)
  * requires Botan 3.6 (to-be-released), ~use https://github.com/TJ-91/botan/tree/nist-pqc-final (merges open PRs)~
    * can use Commit `e70e1bf` (Botan master branch)
* [add-ed448-x448](https://github.com/pqc-thunderbird/rnp/tree/add-ed448-x448)
  * When building with Botan 3.4 or higher, X448/Ed448 is enabled and used for PQC combinations
  * Based on main, needs to be rebased on pqc-cli-tests to actually work correctly due to the issue fixed there. Needs to adapt the python ui tests.
  * PR not yet planned
* [fix-v6-key-sig-justus](https://github.com/pqc-thunderbird/rnp/tree/fix-v6-key-sig-justus)
  * based on main branch directly (rebased to upstream main on 2024-09-20)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2261
* [argon2](https://github.com/pqc-thunderbird/rnp/tree/argon2):
  * Code is in progress, no PR planned yet

Inactive:
* [update-draft-03-cherrypick-x448-ed448-cherrypick-fix-v5-v6-sigs](https://github.com/pqc-thunderbird/rnp/tree/update-draft-03-cherrypick-x448-ed448-cherrypick-fix-v5-v6-sigs) 
  * Cherry-picked commits from add-ed448-x448 to `update-draft-03` and resolve conflicts and adjust cli ui test.
  * Cherry-picked `fix-v6-key-sig-justus`
  * This is the code base that is the candidate for being delivered as part the AP 6.
* [update-draft-03](https://github.com/pqc-thunderbird/rnp/tree/update-draft-03)
  * inactive, replaced by new branch `update-draft-05` which transfers the relevant changes
  * based on `pqc-cli-tests`
  * Address issue #70 and change to three non-parametrized SPHINCS+ algorithms
  * implement SHA3-based KDF
* fix deprecated Kyber warnings: https://github.com/rnpgp/rnp/pull/2249
  * closed since will be changed soon again when final NIST PQC standards are available in Botan


Merged: