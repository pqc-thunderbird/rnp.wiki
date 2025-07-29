Active / unmerged:
* [add-v6-skesk](https://github.com/TJ-91/rnp/tree/add-v6-skesk)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2207 (rebased to upstream main on 2024-09-20)
  * add parsing/generating and processing of v6 SKESK
  * Add `--enable-v6-skesk` CLI option and corresponding `rnp_op_encrypt_enable_skesk_v6()` call
* [feature-subpkt-v4-cert](https://github.com/pqc-thunderbird/rnp/tree/feature-subpkt-v4-cert)
  * No PR to parent project yet
  * Include Features subpacket for v4 certificates (when C-R is enabled) 
  * See #64
* [update-draft-12](https://github.com/pqc-thunderbird/rnp/tree/update-draft-12)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2355
  * version that is compatible with the almost final draft version after WGLC
  * based on update-draft-11 but rebased on main branch (commit 0d5c2b9191b5d28968f4f32bbc36f26a616c6146, june 4th, 2025)
* [argon2-s2ku-aead](https://github.com/pqc-thunderbird/rnp/tree/argon2-s2ku-aead):
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2296
  * (original branch was `argon2`)
  * Adds Argon2 S2K Specifier and S2K usage AEAD for key encryption and SKESKs.

Inactive:
* [update-draft-11](https://github.com/pqc-thunderbird/rnp/tree/update-draft-11)
  * active development branch for next version.
  * updates test vectors / tests and small draft changes
* [update-draft-03-cherrypick-x448-ed448-cherrypick-fix-v5-v6-sigs](https://github.com/pqc-thunderbird/rnp/tree/update-draft-03-cherrypick-x448-ed448-cherrypick-fix-v5-v6-sigs) 
  * Cherry-picked commits from add-ed448-x448 to `update-draft-03` and resolve conflicts and adjust cli ui test.
  * Cherry-picked `fix-v6-key-sig-justus`
  * This is the code base that is the candidate for being delivered as part the AP 6.
* [update-draft-03](https://github.com/pqc-thunderbird/rnp/tree/update-draft-03)
  * inactive, replaced by new branch `update-draft-05` which transfers the relevant changes
* fix deprecated Kyber warnings: https://github.com/rnpgp/rnp/pull/2249
  * closed since will be changed soon again when final NIST PQC standards are available in Botan
* [add-ed448-x448](https://github.com/pqc-thunderbird/rnp/tree/add-ed448-x448)
  * now integrated in update-draft-05
* update-draft-05-fixed: An intermediate update-draft-05 version for use in Proton's PQC interop test
* [update-draft-05](https://github.com/pqc-thunderbird/rnp/tree/update-draft-05)
  * replaced by update-draft-06
* [update-draft-07](https://github.com/pqc-thunderbird/rnp/tree/update-draft-07)
  * replaced by -08
  * KMAC -> SHA3
  * Fix: SPHINCS+ (submission) to final FIPS 205
* [update-draft-08](https://github.com/pqc-thunderbird/rnp/tree/update-draft-08)
  * replaced by update-draft-09
  * assings mlkem code points; removes hash binding
  * fixes: check for SEIPDv2 feature flag when encrypting
* [update-draft-06](https://github.com/pqc-thunderbird/rnp/tree/update-draft-06)
  * replaced by update-draft-12
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2287
  * requires Botan 3.6 (to-be-released), use Commit `e70e1bf` on Botan master branch

Merged:
* [pqc-cli-tests](https://github.com/pqc-thunderbird/rnp/tree/pqc-cli-tests)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2221
* [fix-v6-key-sig-justus](https://github.com/pqc-thunderbird/rnp/tree/fix-v6-key-sig-justus)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2261
* [v6_pqc_2306](https://github.com/pqc-thunderbird/rnp/tree/v6_pqc_2306)
  * PR to parent project: https://github.com/rnpgp/rnp/pull/2126