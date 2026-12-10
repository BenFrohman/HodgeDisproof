# Official CI kernel certificate: run 47091999131 on commit 29159ca0

`kernel-certificate-run47091999131.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15709529873) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/HodgeDisproof/actions/runs/47091999131 (conclusion: success)
- Commit: 29159ca080c06494a41fdadd2a1245d08b268726 (main, "Merge pull request #4 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:02 CT (11:02 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: ec89a0e8c7c088607df8ec6bcd0a9eda6150c17dbf04f43b16d733099d45f11c

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 29159ca0 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.22.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 6 theorems in 2 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 3 of 3 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43953903981) are unchanged and kept as history.
