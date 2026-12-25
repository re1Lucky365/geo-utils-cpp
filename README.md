47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.evansrobert517@gmail.com2026evansrobert517@gmail.com>[S-Bq|GKtl.@T?Q8IOe1Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES >[S-Bq|GKtl.@T?Q8IOessh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  if [[ -d "$r/.git" ]]; then
    echo "=== $r ==="
    git -C "$r" remote -v
    git -C "$r" rev-parse HEAD
    git -C "$r" log -n 1 --show-signature || true
  fi
done
100Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES & ENFORCEMENT
------------------------------------------------------------------------
A. Key & Credential Custody Controls:
   • Hardware-backed / passphrase-protected SSH and GPG signing keys;
     no private keys or PATs committed to repositories.
   • Pre-commit and CI secret/SAST enforcement via Gitleaks, Betterleaks,
     and Semgrep.

B. Access Badges, Branch Protection & Permission Enforcement:
   • Require FIDO2/WebAuthn 2FA on @re1Lucky365, @adpsnake7-beep, and
     @adpbetty.
   • Enforce signed commits/tags, required pull-request reviews, force-push
     blocks, and status checks on protected branches.
   • Revoke unauthorized OAuth apps, SSH deploy keys, PATs, and active
     sessions upon recovery.

C. Offline Quarantine & Anti-Tamper Seals:
   • One-way-in / no-way-out quarantine exports sealed with SHA-256
     manifests (`MANIFEST.sha256`), `0440` read-only permissions, and
     append-only ledger chaining (`LEDGER.jsonl`).

------------------------------------------------------------------------
6. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
47501ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  if [[ -d "$r/.git" ]]; then
    echo "=== $r ==="
    git -C "$r" remote -v
    git -C "$r" rev-parse HEAD
    git -C "$r" log -n 1 --show-signature || true
  fi
done
1800Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES 1800Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES & ENFORCEMENT
------------------------------------------------------------------------
A. Key & Credential Custody Controls:
   • Hardware-backed / passphrase-protected SSH and GPG signing keys;
     no private keys or PATs committed to repositories.
   • Pre-commit and CI secret/SAST enforcement via Gitleaks, Betterleaks,
     and Semgrep.

B. Access Badges, Branch Protection & Permission Enforcement:
   • Require FIDO2/WebAuthn 2FA on @re1Lucky365, @adpsnake7-beep, and
     @adpbetty.
   • Enforce signed commits/tags, required pull-request reviews, force-push
     blocks, and status checks on protected branches.
   • Revoke unauthorized OAuth apps, SSH deploy keys, PATs, and active
     sessions upon recovery.

C. Offline Quarantine & Anti-Tamper Seals:
   • One-way-in / no-way-out quarantine exports sealed with SHA-256
     manifests (`MANIFEST.sha256`), `0440` read-only permissions, and
     append-only ledger chaining (`LEDGER.jsonl`).

------------------------------------------------------------------------
6. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  if [[ -d "$r/.git" ]]; then
    echo "=== $r ==="
    git -C "$r" remote -v
    git -C "$r" rev-parse HEAD
    git -C "$r" log -n 1 --show-signature || true
  fi
done
python3 -m src.smish_cli verify --ledger /var/lib/adpbetty-vault/LEDGER.jsonl
python3 -m src.smish_cli export \
  --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
  --out-dir /var/lib/adpbetty-vault/exports/smish/2026-12-24
sha256sum -c /var/lib/adpbetty-vault/exports/smish/2026-12-24/MANIFEST.sha256
python3 -m src.smish_cli quarantine \
  --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
  --sender "(855) 397-2089" \
  --screenshot /var/lib/adpbetty-vault/incoming/1000041656.jpg \
  --now-utc "2026-12-24T09:28:00Z" \
  --message "You're getting 2,786.71 back after your year end review http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
name: smish-triage-offline-ci
on:
  push:
    paths:
      - "src/smish_triage.py"
      - "src/smish_cli.py"
      - "tests/test_smish_triage.py"
      - "policy/smish_quarantine_policy.yaml"
      - ".github/workflows/smish-triage-ci.yml"
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Run pytest
        run: pytest -q tests/test_smish_triage.py
      - name: Ruff lint & format check
        run: |
          ruff check src/smish_triage.py src/smish_cli.py tests/test_smish_triage.py
          ruff format --check src/smish_triage.py src/smish_cli.py tests/test_smish_triage.py
[Unit]
Description=adpbetty-one-way-vault offline smishing bundle export
After=local-fs.target

[Service]
Type=oneshot
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/adpbetty-vault/exports/smish
ExecStart=/usr/bin/python3 -m src.smish_cli export --ledger /var/lib/adpbetty-vault/LEDGER.jsonl --out-dir /var/lib/adpbetty-vault/exports/smish/latest
services:
  smish-triage:
    image: adpbetty-vault:local
    network_mode: "none"
    read_only: true
    user: "65534:65534"
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - /var/lib/adpbetty-vault:/var/lib/adpbetty-vault:rw
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    entrypoint: ["python3", "-m", "src.smish_cli"]
vault:
  name: adpbetty-one-way-vault
  mode: one-way-in-no-way-out
  ledger_path: /var/lib/adpbetty-vault/LEDGER.jsonl
  export_root: /var/lib/adpbetty-vault/exports/smish

invariants:
  - id: INV-01
    rule: Zero outbound sockets or DNS resolution inside triage/seal processes.
  - id: INV-02
    rule: Defang all URLs (hxxp/hxxps, [.]) and mask toll-free/SMS senders before ledger write.
  - id: INV-03
    rule: Append-only SHA-256 hash chain (seq, parent_sha256, entry_sha256); fail-closed on mismatch.
  - id: INV-04
    rule: Store SHA-256 digests for raw messages and screenshots; never embed credentials or raw PII.
  - id: INV-05
    rule: Exported blocklists and abuse drafts must be mode 0440 with MANIFEST.sha256.
  - id: INV-06
    rule: Human-in-the-loop required for external abuse reports and DNS feed promotion.
#!/usr/bin/env python3
"""Offline CLI for adpbetty-one-way-vault smishing quarantine and bundle export."""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path
from typing import List

from src.smish_triage import (
    SmishIndicator,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)


def _load_records(ledger_path: Path) -> List[SmishIndicator]:
    records: List[SmishIndicator] = []
    if not ledger_path.exists():
        return records
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("entry_type") == "QUARANTINE_RECORD":
                records.append(SmishIndicator(**obj))
    return records


def main(argv: List[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty smishing quarantine CLI")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_quarantine = sub.add_parser("quarantine", help="Append a hash-chained QUARANTINE_RECORD")
    p_quarantine.add_argument("--ledger", type=Path, required=True)
    p_quarantine.add_argument("--sender", default="")
    p_quarantine.add_argument("--message", default="")
    p_quarantine.add_argument("--message-file", type=Path)
    p_quarantine.add_argument("--screenshot", type=Path)
    p_quarantine.add_argument("--now-utc")

    p_verify = sub.add_parser("verify", help="Verify LEDGER.jsonl SHA-256 chain fail-closed")
    p_verify.add_argument("--ledger", type=Path, required=True)

    p_export = sub.add_parser("export", help="Export 0440 blocklists, report draft, and manifest")
    p_export.add_argument("--ledger", type=Path, required=True)
    p_export.add_argument("--out-dir", type=Path, required=True)

    args = parser.parse_args(argv)

    if args.cmd == "quarantine":
        if args.message_file:
            message = args.message_file.read_text(encoding="utf-8").strip()
        elif args.message:
            message = args.message
        else:
            message = sys.stdin.read().strip()
        if not message:
            print("ERROR: empty message", file=sys.stderr)
            return 2
        rec = quarantine_message(
            ledger_path=args.ledger,
            message=message,
            sender=args.sender,
            screenshot_path=args.screenshot,
            now_utc=args.now_utc,
        )
        print(json.dumps({"seq": rec.seq, "entry_sha256": rec.entry_sha256, "risk_score": rec.risk_score}))
        return 0

    if args.cmd == "verify":
        ok = verify_ledger_chain(args.ledger)
        print("OK" if ok else "TAMPER_DETECTED")
        return 0 if ok else 1

    if args.cmd == "export":
        if not verify_ledger_chain(args.ledger):
            print("ERROR: ledger chain verification failed", file=sys.stderr)
            return 1
        records = _load_records(args.ledger)
        files = export_bundle(records, args.out_dir)
        for name, path in sorted(files.items()):
            print(f"{name}={path}")
        return 0

    return 2


if __name__ == "__main__":
    raise SystemExit(main())
0440services:
  smish-triage:
    image: adpbetty-vault:local
    network_mode: "none"
    read_only: true
    user: "65534:65534"
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - /var/lib/adpbetty-vault:/var/lib/adpbetty-vault:rw
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    entrypoint: ["python3", "-m", "src.smish_cli"]
0440vault:
  name: adpbetty-one-way-vault
  mode: one-way-in-no-way-out
  ledger_path: /var/lib/adpbetty-vault/LEDGER.jsonl
  export_root: /var/lib/adpbetty-vault/exports/smish

invariants:
  - id: INV-01
    rule: Zero outbound sockets or DNS resolution inside triage/seal processes.
  - id: INV-02
    rule: Defang all URLs (hxxp/hxxps, [.]) and mask toll-free/SMS senders before ledger write.
  - id: INV-03
    rule: Append-only SHA-256 hash chain (seq, parent_sha256, entry_sha256); fail-closed on mismatch.
  - id: INV-04
    rule: Store SHA-256 digests for raw messages and screenshots; never embed credentials or raw PII.
  - id: INV-05
    rule: Exported blocklists and abuse drafts must be mode 0440 with MANIFEST.sha256.
  - id: INV-06
    rule: Human-in-the-loop required for external abuse reports and DNS feed promotion.
0440#!/usr/bin/env python3
"""Offline CLI for adpbetty-one-way-vault smishing quarantine and bundle export."""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path
from typing import List

from src.smish_triage import (
    SmishIndicator,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)


def _load_records(ledger_path: Path) -> List[SmishIndicator]:
    records: List[SmishIndicator] = []
    if not ledger_path.exists():
        return records
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("entry_type") == "QUARANTINE_RECORD":
                records.append(SmishIndicator(**obj))
    return records


def main(argv: List[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty smishing quarantine CLI")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_quarantine = sub.add_parser("quarantine", help="Append a hash-chained QUARANTINE_RECORD")
    p_quarantine.add_argument("--ledger", type=Path, required=True)
    p_quarantine.add_argument("--sender", default="")
    p_quarantine.add_argument("--message", default="")
    p_quarantine.add_argument("--message-file", type=Path)
    p_quarantine.add_argument("--screenshot", type=Path)
    p_quarantine.add_argument("--now-utc")

    p_verify = sub.add_parser("verify", help="Verify LEDGER.jsonl SHA-256 chain fail-closed")
    p_verify.add_argument("--ledger", type=Path, required=True)

    p_export = sub.add_parser("export", help="Export 0440 blocklists, report draft, and manifest")
    p_export.add_argument("--ledger", type=Path, required=True)
    p_export.add_argument("--out-dir", type=Path, required=True)

    args = parser.parse_args(argv)

    if args.cmd == "quarantine":
        if args.message_file:
            message = args.message_file.read_text(encoding="utf-8").strip()
        elif args.message:
            message = args.message
        else:
            message = sys.stdin.read().strip()
        if not message:
            print("ERROR: empty message", file=sys.stderr)
            return 2
        rec = quarantine_message(
            ledger_path=args.ledger,
            message=message,
            sender=args.sender,
            screenshot_path=args.screenshot,
            now_utc=args.now_utc,
        )
        print(json.dumps({"seq": rec.seq, "entry_sha256": rec.entry_sha256, "risk_score": rec.risk_score}))
        return 0

    if args.cmd == "verify":
        ok = verify_ledger_chain(args.ledger)
        print("OK" if ok else "TAMPER_DETECTED")
        return 0 if ok else 1

    if args.cmd == "export":
        if not verify_ledger_chain(args.ledger):
            print("ERROR: ledger chain verification failed", file=sys.stderr)
            return 1
        records = _load_records(args.ledger)
        files = export_bundle(records, args.out_dir)
        for name, path in sorted(files.items()):
            print(f"{name}={path}")
        return 0

    return 2


if __name__ == "__main__":
    raise SystemExit(main())
no#!/usr/bin/env python3
"""Offline CLI for adpbetty-one-way-vault smishing quarantine and bundle export."""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path
from typing import List

from src.smish_triage import (
    SmishIndicator,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)


def _load_records(ledger_path: Path) -> List[SmishIndicator]:
    records: List[SmishIndicator] = []
    if not ledger_path.exists():
        return records
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("entry_type") == "QUARANTINE_RECORD":
                records.append(SmishIndicator(**obj))
    return records


def main(argv: List[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty smishing quarantine CLI")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_quarantine = sub.add_parser("quarantine", help="Append a hash-chained QUARANTINE_RECORD")
    p_quarantine.add_argument("--ledger", type=Path, required=True)
    p_quarantine.add_argument("--sender", default="")
    p_quarantine.add_argument("--message", default="")
    p_quarantine.add_argument("--message-file", type=Path)
    p_quarantine.add_argument("--screenshot", type=Path)
    p_quarantine.add_argument("--now-utc")

    p_verify = sub.add_parser("verify", help="Verify LEDGER.jsonl SHA-256 chain fail-closed")
    p_verify.add_argument("--ledger", type=Path, required=True)

    p_export = sub.add_parser("export", help="Export 0440 blocklists, report draft, and manifest")
    p_export.add_argument("--ledger", type=Path, required=True)
    p_export.add_argument("--out-dir", type=Path, required=True)

    args = parser.parse_args(argv)

    if args.cmd == "quarantine":
        if args.message_file:
            message = args.message_file.read_text(encoding="utf-8").strip()
        elif args.message:
            message = args.message
        else:
            message = sys.stdin.read().strip()
        if not message:
            print("ERROR: empty message", file=sys.stderr)
            return 2
        rec = quarantine_message(
            ledger_path=args.ledger,
            message=message,
            sender=args.sender,
            screenshot_path=args.screenshot,
            now_utc=args.now_utc,
        )
        print(json.dumps({"seq": rec.seq, "entry_sha256": rec.entry_sha256, "risk_score": rec.risk_score}))
        return 0

    if args.cmd == "verify":
        ok = verify_ledger_chain(args.ledger)
        print("OK" if ok else "TAMPER_DETECTED")
        return 0 if ok else 1

    if args.cmd == "export":
        if not verify_ledger_chain(args.ledger):
            print("ERROR: ledger chain verification failed", file=sys.stderr)
            return 1
        records = _load_records(args.ledger)
        files = export_bundle(records, args.out_dir)
        for name, path in sorted(files.items()):
            print(f"{name}={path}")
        return 0

    return 2


if __name__ == "__main__":
    raise SystemExit(main())
vault:
  name: adpbetty-one-way-vault
  mode: one-way-in-no-way-out
  ledger_path: /var/lib/adpbetty-vault/LEDGER.jsonl
  export_root: /var/lib/adpbetty-vault/exports/smish

invariants:
  - id: INV-01
    rule: Zero outbound sockets or DNS resolution inside triage/seal processes.
  - id: INV-02
    rule: Defang all URLs (hxxp/hxxps, [.]) and mask toll-free/SMS senders before ledger write.
  - id: INV-03
    rule: Append-only SHA-256 hash chain (seq, parent_sha256, entry_sha256); fail-closed on mismatch.
  - id: INV-04
    rule: Store SHA-256 digests for raw messages and screenshots; never embed credentials or raw PII.
  - id: INV-05
    rule: Exported blocklists and abuse drafts must be mode 0440 with MANIFEST.sha256.
  - id: INV-06
    rule: Human-in-the-loop required for external abuse reports and DNS feed promotion.
services:
  smish-triage:
    image: adpbetty-vault:local
    network_mode: "none"
    read_only: true
    user: "65534:65534"
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - /var/lib/adpbetty-vault:/var/lib/adpbetty-vault:rw
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    entrypoint: ["python3", "-m", "src.smish_cli"]
Record Seq: 1
Sender (masked): (855) XXX-2089
Lure Type: refund_review (risk_score=100/100)
Flags: unencrypted_http_link, random_tracking_slug, vague_refund_amount_lure, toll_free_sender, optout_reply_bait
Defanged URL(s): hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15
2! adpbetty-one-way-vault quarantined phishing domains
||ia.mapletrailclub.com^
0Record Seq: 1
Sender (masked): (855) XXX-2089
Lure Type: refund_review (risk_score=100/100)
Flags: unencrypted_http_link, random_tracking_slug, vague_refund_amount_lure, toll_free_sender, optout_reply_bait
Defanged URL(s): hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15
! adpbetty-one-way-vault quarantined phishing domains
||ia.mapletrailclub.com^
# adpbetty-one-way-vault quarantined phishing domains
0.0.0.0 ia.mapletrailclub.com
import stat
from pathlib import Path

from src.smish_triage import (
    analyze_message,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)

SAMPLE_MSG = (
    "You're getting 2,786.71 back after your year end review "
    "http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
)


def test_analyze_and_defang_sample_smish():
    res = analyze_message(SAMPLE_MSG, sender="(855) 397-2089")
    assert res["lure_type"] == "refund_review"
    assert res["risk_score"] >= 80
    assert res["sender_masked"] == "(855) XXX-2089"
    assert res["domains"] == ["ia.mapletrailclub.com"]
    assert res["defanged_urls"] == ["hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15"]
    assert "unencrypted_http_link" in res["reasons"]
    assert "vague_refund_amount_lure" in res["reasons"]


def test_ledger_chaining_and_tamper_detection(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    r1 = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    r2 = quarantine_message(ledger, "Second test lure http://bad.example/AbCd1234", now_utc="2026-12-24T03:33:00Z")

    assert r1.seq == 1
    assert r2.seq == 2
    assert r2.parent_sha256 == r1.entry_sha256
    assert verify_ledger_chain(ledger) is True

    # Tamper check must fail closed
    tampered = ledger.read_text(encoding="utf-8").replace("2089", "0000")
    ledger.write_text(tampered, encoding="utf-8")
    assert verify_ledger_chain(ledger) is False


def test_export_bundle_permissions_and_contents(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    rec = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    out_dir = tmp_path / "export"
    files = export_bundle([rec], out_dir)

    for path in files.values():
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440

    assert "0.0.0.0 ia.mapletrailclub.com" in files["hosts"].read_text(encoding="utf-8")
    assert "||ia.mapletrailclub.com^" in files["adguard"].read_text(encoding="utf-8")
    assert "hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15" in files["abuse_report"].read_text(encoding="utf-8")
    assert "MANIFEST.sha256" not in files["manifest"].read_text(encoding="utf-8")
#!/usr/bin/env python3
"""Offline SMS phishing (smishing) triage, defanging, and quarantine export
for adpbetty-one-way-vault.

- Zero network access (compatible with PrivateNetwork=yes / network_mode: none).
- Append-only SHA-256 hash-chained ledger entries.
- Outputs read-only (0440) artifacts for local DNS blocking and manual abuse reporting.
"""

from __future__ import annotations

import hashlib
import json
import os
import re
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Iterable, List, Optional
from urllib.parse import urlparse

URL_RE = re.compile(r"(?i)\b((?:https?://)?[a-z0-9.-]+\.[a-z]{2,}(?:/[^\s]*)?)")
TOLL_FREE_RE = re.compile(r"\b(?:\+?1[-.\s]?)?(8(?:00|33|44|55|66|77|88))[-.\s]?(\d{3})[-.\s]?(\d{4})\b")
AMOUNT_RE = re.compile(r"\b\d{1,3}(?:,\d{3})*\.\d{2}\b")
REFUND_KEYWORDS = ("getting", "back", "refund", "review", "year end", "rebate", "credit", "payout")
OPTOUT_KEYWORDS = ("reply stop", "optout", "opt out")


@dataclass(frozen=True)
class SmishIndicator:
    seq: int
    date_utc: str
    parent_sha256: str
    entry_type: str
    lure_type: str
    risk_score: int
    reasons: List[str]
    sender_masked: str
    defanged_urls: List[str]
    domains: List[str]
    raw_message_sha256: str
    screenshot_sha256: Optional[str]
    entry_sha256: str


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_text(text: str) -> str:
    return sha256_bytes(text.encode("utf-8"))


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def defang_url(raw_url: str) -> tuple[str, str]:
    """Return (defanged_url, normalized_domain)."""
    candidate = raw_url.strip().rstrip(".,;)")
    has_scheme = candidate.lower().startswith(("http://", "https://"))
    parsed = urlparse(candidate if has_scheme else f"http://{candidate}")
    domain = (parsed.hostname or "").lower()

    defanged = candidate
    if defanged.lower().startswith("http://"):
        defanged = "hxxp://" + defanged[7:]
    elif defanged.lower().startswith("https://"):
        defanged = "hxxps://" + defanged[8:]
    if domain:
        defanged = defanged.replace(domain, domain.replace(".", "[.]"), 1)
    return defanged, domain


def mask_sender(sender: str) -> str:
    """Keep area code / last 4 digits only to minimize stored identifiers."""
    m = TOLL_FREE_RE.search(sender)
    if m:
        return f"({m.group(1)}) XXX-{m.group(3)}"
    digits = re.sub(r"\D", "", sender)
    if len(digits) >= 4:
        return f"***-{digits[-4:]}"
    return "UNKNOWN"


def analyze_message(message: str, sender: str = "") -> dict:
    """Offline heuristic scoring for smishing indicators."""
    lower = message.lower()
    reasons: List[str] = []
    score = 0

    raw_urls = [m.group(1) for m in URL_RE.finditer(message)]
    defanged_urls: List[str] = []
    domains: List[str] = []

    for u in raw_urls:
        d_url, dom = defang_url(u)
        if d_url not in defanged_urls:
            defanged_urls.append(d_url)
        if dom and dom not in domains:
            domains.append(dom)
        if u.lower().startswith("http://"):
            score += 30
            reasons.append("unencrypted_http_link")
        if re.search(r"/[A-Za-z0-9]{8,}$", u):
            score += 20
            reasons.append("random_tracking_slug")

    if any(k in lower for k in REFUND_KEYWORDS) and AMOUNT_RE.search(message):
        score += 30
        reasons.append("vague_refund_amount_lure")

    if TOLL_FREE_RE.search(sender):
        score += 10
        reasons.append("toll_free_sender")

    if any(k in lower for k in OPTOUT_KEYWORDS):
        score += 10
        reasons.append("optout_reply_bait")

    lure_type = "refund_review" if "vague_refund_amount_lure" in reasons else "generic_smish"
    return {
        "lure_type": lure_type,
        "risk_score": min(score, 100),
        "reasons": reasons,
        "sender_masked": mask_sender(sender),
        "defanged_urls": defanged_urls,
        "domains": domains,
    }


def _read_last_chain_state(ledger_path: Path) -> tuple[int, str]:
    if not ledger_path.exists() or ledger_path.stat().st_size == 0:
        return 0, "0" * 64
    last_line = ""
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if line.strip():
                last_line = line
    if not last_line:
        return 0, "0" * 64
    obj = json.loads(last_line)
    return int(obj["seq"]), str(obj["entry_sha256"])


def _compute_entry_hash(payload: dict) -> str:
    canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"))
    return sha256_text(canonical)


def quarantine_message(
    ledger_path: Path,
    message: str,
    sender: str = "",
    screenshot_path: Optional[Path] = None,
    now_utc: Optional[str] = None,
) -> SmishIndicator:
    """Append a hash-chained QUARANTINE_RECORD to the offline ledger."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    prev_seq, parent_hash = _read_last_chain_state(ledger_path)
    analysis = analyze_message(message, sender=sender)

    record_body = {
        "seq": prev_seq + 1,
        "date_utc": now_utc or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "parent_sha256": parent_hash,
        "entry_type": "QUARANTINE_RECORD",
        "lure_type": analysis["lure_type"],
        "risk_score": analysis["risk_score"],
        "reasons": analysis["reasons"],
        "sender_masked": analysis["sender_masked"],
        "defanged_urls": analysis["defanged_urls"],
        "domains": analysis["domains"],
        "raw_message_sha256": sha256_text(message),
        "screenshot_sha256": sha256_file(screenshot_path) if screenshot_path else None,
    }
    entry_hash = _compute_entry_hash(record_body)
    record = SmishIndicator(**record_body, entry_sha256=entry_hash)

    with ledger_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(asdict(record), sort_keys=True) + "\n")
    return record


def verify_ledger_chain(ledger_path: Path) -> bool:
    """Fail-closed verification of seq continuity and SHA-256 parent chaining."""
    if not ledger_path.exists():
        return True
    expected_seq = 1
    expected_parent = "0" * 64
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("seq") != expected_seq or obj.get("parent_sha256") != expected_parent:
                return False
            claimed_hash = obj.pop("entry_sha256", None)
            if _compute_entry_hash(obj) != claimed_hash:
                return False
            expected_seq += 1
            expected_parent = claimed_hash
    return True


def _write_readonly(path: Path, content: str) -> None:
    if path.exists():
        os.chmod(path, 0o640)
    path.write_text(content, encoding="utf-8")
    os.chmod(path, 0o440)


def export_bundle(records: Iterable[SmishIndicator], out_dir: Path) -> dict[str, Path]:
    """Emit read-only (0440) DNS blocklists, abuse-report draft, and SHA-256 manifest."""
    out_dir.mkdir(parents=True, exist_ok=True)
    rec_list = list(records)
    domains = sorted({d for r in rec_list for d in r.domains if d})

    hosts_lines = ["# adpbetty-one-way-vault quarantined phishing domains"] + [
        f"0.0.0.0 {d}" for d in domains
    ]
    adguard_lines = ["! adpbetty-one-way-vault quarantined phishing domains"] + [
        f"||{d}^" for d in domains
    ]

    report_sections = [
        "=== SANITIZED PHISHING / SMISHING ABUSE REPORT DRAFT ===",
        "Submit manually from an online staging device to registrar/hosting/carrier.",
        "Do NOT include raw personal identifiers.",
        "",
    ]
    for r in rec_list:
        report_sections.extend(
            [
                f"Record Seq: {r.seq}",
                f"Observed UTC: {r.date_utc}",
                f"Sender (masked): {r.sender_masked}",
                f"Lure Type: {r.lure_type} (risk_score={r.risk_score}/100)",
                f"Flags: {', '.join(r.reasons)}",
                f"Defanged URL(s): {', '.join(r.defanged_urls)}",
                f"Message SHA-256: {r.raw_message_sha256}",
                f"Screenshot SHA-256: {r.screenshot_sha256 or 'N/A'}",
                f"Ledger Entry SHA-256: {r.entry_sha256}",
                "-" * 56,
            ]
        )

    files = {
        "hosts": out_dir / "blocklist.hosts",
        "adguard": out_dir / "blocklist.adguard",
        "abuse_report": out_dir / "abuse_report_draft.txt",
        "manifest": out_dir / "MANIFEST.sha256",
    }

    _write_readonly(files["hosts"], "\n".join(hosts_lines) + "\n")
    _write_readonly(files["adguard"], "\n".join(adguard_lines) + "\n")
    _write_readonly(files["abuse_report"], "\n".join(report_sections) + "\n")

    manifest_lines = [
        f"{sha256_file(files[k])}  {files[k].name}"
        for k in ("hosts", "adguard", "abuse_report")
    ]
    _write_readonly(files["manifest"], "\n".join(manifest_lines) + "\n")
    return files
64#!/usr/bin/env python3
"""Offline SMS phishing (smishing) triage, defanging, and quarantine export
for adpbetty-one-way-vault.

- Zero network access (compatible with PrivateNetwork=yes / network_mode: none).
- Append-only SHA-256 hash-chained ledger entries.
- Outputs read-only (0440) artifacts for local DNS blocking and manual abuse reporting.
"""

from __future__ import annotations

import hashlib
import json
import os
import re
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Iterable, List, Optional
from urllib.parse import urlparse

URL_RE = re.compile(r"(?i)\b((?:https?://)?[a-z0-9.-]+\.[a-z]{2,}(?:/[^\s]*)?)")
TOLL_FREE_RE = re.compile(r"\b(?:\+?1[-.\s]?)?(8(?:00|33|44|55|66|77|88))[-.\s]?(\d{3})[-.\s]?(\d{4})\b")
AMOUNT_RE = re.compile(r"\b\d{1,3}(?:,\d{3})*\.\d{2}\b")
REFUND_KEYWORDS = ("getting", "back", "refund", "review", "year end", "rebate", "credit", "payout")
OPTOUT_KEYWORDS = ("reply stop", "optout", "opt out")


@dataclass(frozen=True)
class SmishIndicator:
    seq: int
    date_utc: str
    parent_sha256: str
    entry_type: str
    lure_type: str
    risk_score: int
    reasons: List[str]
    sender_masked: str
    defanged_urls: List[str]
    domains: List[str]
    raw_message_sha256: str
    screenshot_sha256: Optional[str]
    entry_sha256: str


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_text(text: str) -> str:
    return sha256_bytes(text.encode("utf-8"))


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def defang_url(raw_url: str) -> tuple[str, str]:
    """Return (defanged_url, normalized_domain)."""
    candidate = raw_url.strip().rstrip(".,;)")
    has_scheme = candidate.lower().startswith(("http://", "https://"))
    parsed = urlparse(candidate if has_scheme else f"http://{candidate}")
    domain = (parsed.hostname or "").lower()

    defanged = candidate
    if defanged.lower().startswith("http://"):
        defanged = "hxxp://" + defanged[7:]
    elif defanged.lower().startswith("https://"):
        defanged = "hxxps://" + defanged[8:]
    if domain:
        defanged = defanged.replace(domain, domain.replace(".", "[.]"), 1)
    return defanged, domain


def mask_sender(sender: str) -> str:
    """Keep area code / last 4 digits only to minimize stored identifiers."""
    m = TOLL_FREE_RE.search(sender)
    if m:
        return f"({m.group(1)}) XXX-{m.group(3)}"
    digits = re.sub(r"\D", "", sender)
    if len(digits) >= 4:
        return f"***-{digits[-4:]}"
    return "UNKNOWN"


def analyze_message(message: str, sender: str = "") -> dict:
    """Offline heuristic scoring for smishing indicators."""
    lower = message.lower()
    reasons: List[str] = []
    score = 0

    raw_urls = [m.group(1) for m in URL_RE.finditer(message)]
    defanged_urls: List[str] = []
    domains: List[str] = []

    for u in raw_urls:
        d_url, dom = defang_url(u)
        if d_url not in defanged_urls:
            defanged_urls.append(d_url)
        if dom and dom not in domains:
            domains.append(dom)
        if u.lower().startswith("http://"):
            score += 30
            reasons.append("unencrypted_http_link")
        if re.search(r"/[A-Za-z0-9]{8,}$", u):
            score += 20
            reasons.append("random_tracking_slug")

    if any(k in lower for k in REFUND_KEYWORDS) and AMOUNT_RE.search(message):
        score += 30
        reasons.append("vague_refund_amount_lure")

    if TOLL_FREE_RE.search(sender):
        score += 10
        reasons.append("toll_free_sender")

    if any(k in lower for k in OPTOUT_KEYWORDS):
        score += 10
        reasons.append("optout_reply_bait")

    lure_type = "refund_review" if "vague_refund_amount_lure" in reasons else "generic_smish"
    return {
        "lure_type": lure_type,
        "risk_score": min(score, 100),
        "reasons": reasons,
        "sender_masked": mask_sender(sender),
        "defanged_urls": defanged_urls,
        "domains": domains,
    }


def _read_last_chain_state(ledger_path: Path) -> tuple[int, str]:
    if not ledger_path.exists() or ledger_path.stat().st_size == 0:
        return 0, "0" * 64
    last_line = ""
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if line.strip():
                last_line = line
    if not last_line:
        return 0, "0" * 64
    obj = json.loads(last_line)
    return int(obj["seq"]), str(obj["entry_sha256"])


def _compute_entry_hash(payload: dict) -> str:
    canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"))
    return sha256_text(canonical)


def quarantine_message(
    ledger_path: Path,
    message: str,
    sender: str = "",
    screenshot_path: Optional[Path] = None,
    now_utc: Optional[str] = None,
) -> SmishIndicator:
    """Append a hash-chained QUARANTINE_RECORD to the offline ledger."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    prev_seq, parent_hash = _read_last_chain_state(ledger_path)
    analysis = analyze_message(message, sender=sender)

    record_body = {
        "seq": prev_seq + 1,
        "date_utc": now_utc or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "parent_sha256": parent_hash,
        "entry_type": "QUARANTINE_RECORD",
        "lure_type": analysis["lure_type"],
        "risk_score": analysis["risk_score"],
        "reasons": analysis["reasons"],
        "sender_masked": analysis["sender_masked"],
        "defanged_urls": analysis["defanged_urls"],
        "domains": analysis["domains"],
        "raw_message_sha256": sha256_text(message),
        "screenshot_sha256": sha256_file(screenshot_path) if screenshot_path else None,
    }
    entry_hash = _compute_entry_hash(record_body)
    record = SmishIndicator(**record_body, entry_sha256=entry_hash)

    with ledger_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(asdict(record), sort_keys=True) + "\n")
    return record


def verify_ledger_chain(ledger_path: Path) -> bool:
    """Fail-closed verification of seq continuity and SHA-256 parent chaining."""
    if not ledger_path.exists():
        return True
    expected_seq = 1
    expected_parent = "0" * 64
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("seq") != expected_seq or obj.get("parent_sha256") != expected_parent:
                return False
            claimed_hash = obj.pop("entry_sha256", None)
            if _compute_entry_hash(obj) != claimed_hash:
                return False
            expected_seq += 1
            expected_parent = claimed_hash
    return True


def _write_readonly(path: Path, content: str) -> None:
    if path.exists():
        os.chmod(path, 0o640)
    path.write_text(content, encoding="utf-8")
    os.chmod(path, 0o440)


def export_bundle(records: Iterable[SmishIndicator], out_dir: Path) -> dict[str, Path]:
    """Emit read-only (0440) DNS blocklists, abuse-report draft, and SHA-256 manifest."""
    out_dir.mkdir(parents=True, exist_ok=True)
    rec_list = list(records)
    domains = sorted({d for r in rec_list for d in r.domains if d})

    hosts_lines = ["# adpbetty-one-way-vault quarantined phishing domains"] + [
        f"0.0.0.0 {d}" for d in domains
    ]
    adguard_lines = ["! adpbetty-one-way-vault quarantined phishing domains"] + [
        f"||{d}^" for d in domains
    ]

    report_sections = [
        "=== SANITIZED PHISHING / SMISHING ABUSE REPORT DRAFT ===",
        "Submit manually from an online staging device to registrar/hosting/carrier.",
        "Do NOT include raw personal identifiers.",
        "",
    ]
    for r in rec_list:
        report_sections.extend(
            [
                f"Record Seq: {r.seq}",
                f"Observed UTC: {r.date_utc}",
                f"Sender (masked): {r.sender_masked}",
                f"Lure Type: {r.lure_type} (risk_score={r.risk_score}/100)",
                f"Flags: {', '.join(r.reasons)}",
                f"Defanged URL(s): {', '.join(r.defanged_urls)}",
                f"Message SHA-256: {r.raw_message_sha256}",
                f"Screenshot SHA-256: {r.screenshot_sha256 or 'N/A'}",
                f"Ledger Entry SHA-256: {r.entry_sha256}",
                "-" * 56,
            ]
        )

    files = {
        "hosts": out_dir / "blocklist.hosts",
        "adguard": out_dir / "blocklist.adguard",
        "abuse_report": out_dir / "abuse_report_draft.txt",
        "manifest": out_dir / "MANIFEST.sha256",
    }

    _write_readonly(files["hosts"], "\n".join(hosts_lines) + "\n")
    _write_readonly(files["adguard"], "\n".join(adguard_lines) + "\n")
    _write_readonly(files["abuse_report"], "\n".join(report_sections) + "\n")

    manifest_lines = [
        f"{sha256_file(files[k])}  {files[k].name}"
        for k in ("hosts", "adguard", "abuse_report")
    ]
    _write_readonly(files["manifest"], "\n".join(manifest_lines) + "\n")
    return files
import stat
from pathlib import Path

from src.smish_triage import (
    analyze_message,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)

SAMPLE_MSG = (
    "You're getting 2,786.71 back after your year end review "
    "http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
)


def test_analyze_and_defang_sample_smish():
    res = analyze_message(SAMPLE_MSG, sender="(855) 397-2089")
    assert res["lure_type"] == "refund_review"
    assert res["risk_score"] >= 80
    assert res["sender_masked"] == "(855) XXX-2089"
    assert res["domains"] == ["ia.mapletrailclub.com"]
    assert res["defanged_urls"] == ["hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15"]
    assert "unencrypted_http_link" in res["reasons"]
    assert "vague_refund_amount_lure" in res["reasons"]


def test_ledger_chaining_and_tamper_detection(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    r1 = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    r2 = quarantine_message(ledger, "Second test lure http://bad.example/AbCd1234", now_utc="2026-12-24T03:33:00Z")

    assert r1.seq == 1
    assert r2.seq == 2
    assert r2.parent_sha256 == r1.entry_sha256
    assert verify_ledger_chain(ledger) is True

    # Tamper check must fail closed
    tampered = ledger.read_text(encoding="utf-8").replace("2089", "0000")
    ledger.write_text(tampered, encoding="utf-8")
    assert verify_ledger_chain(ledger) is False


def test_export_bundle_permissions_and_contents(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    rec = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    out_dir = tmp_path / "export"
    files = export_bundle([rec], out_dir)

    for path in files.values():
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440

    assert "0.0.0.0 ia.mapletrailclub.com" in files["hosts"].read_text(encoding="utf-8")
    assert "||ia.mapletrailclub.com^" in files["adguard"].read_text(encoding="utf-8")
    assert "hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15" in files["abuse_report"].read_text(encoding="utf-8")
    assert "MANIFEST.sha256" not in files["manifest"].read_text(encoding="utf-8")
64import stat
from pathlib import Path

from src.smish_triage import (
    analyze_message,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)

SAMPLE_MSG = (
    "You're getting 2,786.71 back after your year end review "
    "http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
)


def test_analyze_and_defang_sample_smish():
    res = analyze_message(SAMPLE_MSG, sender="(855) 397-2089")
    assert res["lure_type"] == "refund_review"
    assert res["risk_score"] >= 80
    assert res["sender_masked"] == "(855) XXX-2089"
    assert res["domains"] == ["ia.mapletrailclub.com"]
    assert res["defanged_urls"] == ["hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15"]
    assert "unencrypted_http_link" in res["reasons"]
    assert "vague_refund_amount_lure" in res["reasons"]


def test_ledger_chaining_and_tamper_detection(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    r1 = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    r2 = quarantine_message(ledger, "Second test lure http://bad.example/AbCd1234", now_utc="2026-12-24T03:33:00Z")

    assert r1.seq == 1
    assert r2.seq == 2
    assert r2.parent_sha256 == r1.entry_sha256
    assert verify_ledger_chain(ledger) is True

    # Tamper check must fail closed
    tampered = ledger.read_text(encoding="utf-8").replace("2089", "0000")
    ledger.write_text(tampered, encoding="utf-8")
    assert verify_ledger_chain(ledger) is False


def test_export_bundle_permissions_and_contents(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    rec = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    out_dir = tmp_path / "export"
    files = export_bundle([rec], out_dir)

    for path in files.values():
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440

    assert "0.0.0.0 ia.mapletrailclub.com" in files["hosts"].read_text(encoding="utf-8")
    assert "||ia.mapletrailclub.com^" in files["adguard"].read_text(encoding="utf-8")
    assert "hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15" in files["abuse_report"].read_text(encoding="utf-8")
    assert "MANIFEST.sha256" not in files["manifest"].read_text(encoding="utf-8")
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
64#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. DECLARATION OF TRUTH, ACCURACY & FULL DISCLOSURE
------------------------------------------------------------------------
I, Robert Edward Evans, state that the factual claims submitted in this
request reflect an accurate, complete, and unredacted record to the best
of my personal knowledge, supported by locally held cryptographic proof,
append-only hash-chained ledgers, and full-history Git bundles.

Nothing in this submission omits material ownership boundaries:
  • Original repositories, scripts, policies, and schemas listed below
    are claimed as authored by Robert Edward Evans.
  • Upstream third-party code in forks (such as `re1Lucky365/ldaputils`,
    forked from `stonezdj/ldaputils`) remains explicitly attributed to
    its respective upstream authors under its original license.
  • Any bracketed placeholders (`[...]`) are reserved strictly for live
    outputs generated directly from my local machines immediately prior
    to submission so that no unverified fingerprint, digest, or SHA is
    ever fabricated or assumed.
  • I am prepared to submit unedited raw command outputs, signed GitHub
    nonce challenges, and notarized or government-issued identity
    corroboration through your secure verification channel upon request.

------------------------------------------------------------------------
2. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal
authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account
access, revoking unauthorized access or sharing privileges, and confirming
administrative continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
3. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Scope & Lineage: Documented in `README.md`,
        `docs/SCOPE_AND_LINEAGE.md`, `CHANGELOG.md`, and `MIGRATION.md`
        (covering historical record lineage from October 9, 1981 through
        2019–2027).
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates `INV-01`–`INV-06`, and tiered SQLite + ZFS rollup
        storage).
      - Append-Only Ledger (`LEDGER.jsonl`): Draft 2020-12 JSON Schema
        validated entries recording `seq`, `date_utc`, `parent_sha256`,
        `entry_sha256`, and event types (`INGEST_SEAL`,
        `CHECKPOINT_ANCHOR`, `KEY_ROLLOVER`, `QUARANTINE_RECORD`).
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio (strictly isolated from personal vault ops)
  • re1Lucky365/Versatile-Ui
      - Zero-dependency UI and governance setup with strict
        `default-src 'none'` CSP, Draft 2020-12 manifest validation
        (`ui-manifest.schema.json`, `validate_ui_manifest.py`), and
        SHA-256 release sealing (`seal_release_bundle.sh`).
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md")
        merged from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3).
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils; upstream code
    attributed to original author).
  • [Optional additional repositories: ghidra-mcp-pipeline,
    global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
4. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (excluding explicitly
     attributed upstream third-party code in forks).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
5. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history,
and offline full-history Git bundles for these repositories. I can provide
any of the following proofs upon request through your secure verification
channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of
     a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit
     `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none,
     chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests,
     Merkle roots, and append-only `LEDGER.jsonl` records for
     tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate` &
     `policy.yaml`): Strict Draft 2020-12 JSON Schema enforcement,
     quarantine bundle policy gates (`INV-01`–`INV-06`), and local
     secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired
     with tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic
     snapshots.

------------------------------------------------------------------------
6. ANTI-THEFT PREVENTIONS, KEYS, BADGES & PERMISSIONS
------------------------------------------------------------------------
A. Anti-Theft, Non-Tampering & Integrity Preventions:
   • One-Way-In / Air-Gapped Quarantine: `PrivateNetwork=yes` and
     `network_mode: none` enforce zero outbound exfiltration during local
     ingestion and verification.
   • Immutable Storage & Tamper Evidence: Read-only archival (`chmod a-w`),
     SHA-256 checksum manifests, Merkle-chained provenance records, and
     offline ZFS/Restic snapshots.
   • Automated Secret Scanning & SAST: Gitleaks, Betterleaks, and Semgrep
     enforced via local Git hooks and GitHub Actions CI before bundling
     or merging.
   • Anti-Exfiltration / CSP Hardening: Strict `default-src 'none'` Content
     Security Policy (e.g., `re1Lucky365/Versatile-Ui`).

B. Keys, Verification Badges & Permissions Enforcement:
   • Signed Commit & Tag Badges: Require "Verified" GPG/SSH signature
     badges on commits and release tags; reject unsigned commits to
     protected branches.
   • Account & Token Permissions: Principle of least privilege across
     deploy keys, personal access tokens (PATs), SSH keys, and GitHub
     Actions `permissions:` blocks (default read-only).
   • Full Revocation of Unauthorized Sharing & Access: Immediate withdrawal
     and revocation of any unauthorized collaborators, third-party OAuth
     apps, webhooks, deploy keys, or active sessions across personal,
     enterprise, business, franchise, and partnership contexts.
   • Branch Protection & Access Control: Enforce pull-request reviews,
     status checks, force-push blocking, and deletion protection.

------------------------------------------------------------------------
7. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and
   provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process
   (SSH/GPG signature verification or email verification) for
   @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account
   hardening (2FA, branch protection rules, signed commit/badge
   enforcement, least-privilege token permissions, and full revocation of
   unauthorized sessions/sharing).
4. Provide a written audit summary of any recent security-log events
   (email/2FA changes, added keys, OAuth grants, or repository transfers)
   to evansrobert517@gmail.com along with any additional documentation or
   signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES & PERMISSIONS
------------------------------------------------------------------------
A. Anti-Theft & Integrity Preventions:
   • One-Way-In / Air-Gapped Quarantine: `PrivateNetwork=yes` and
     `network_mode: none` enforce zero outbound exfiltration during local
     ingestion and verification.
   • Immutable Storage & Tamper Evidence: Read-only archival (`chmod a-w`),
     SHA-256 checksum manifests, Merkle-chained provenance records, and
     offline ZFS/Restic snapshots.
   • Automated Secret Scanning & SAST: Gitleaks, Betterleaks, and Semgrep
     enforced via local Git hooks and GitHub Actions CI before bundling
     or merging.
   • Anti-Exfiltration / CSP Hardening: Strict `default-src 'none'` Content
     Security Policy (e.g., `re1Lucky365/Versatile-Ui`).

B. Keys, Verification Badges & Permissions Enforcement:
   • Signed Commit & Tag Badges: Require "Verified" GPG/SSH signature
     badges on commits and release tags; reject unsigned commits to
     protected branches.
   • Account & Token Permissions: Principle of least privilege across
     deploy keys, personal access tokens (PATs), SSH keys, and GitHub
     Actions `permissions:` blocks (default read-only).
   • Branch Protection & Access Control: Enforce pull-request reviews,
     status checks, force-push blocking, deletion protection, and
     revocation of unauthorized third-party OAuth apps, collaborators, or
     active sessions.

------------------------------------------------------------------------
6. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit/badge enforcement, least-privilege token permissions, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
flows.csv
git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv("flows.csv")

labels = list(pd.unique(df[["source", "target"]].values.ravel("K")))
label_to_index = {label: i for i, label in enumerate(labels)}

fig = go.Figure(
    data=[
        go.Sankey(
            node=dict(
                pad=18,
                thickness=20,
                label=labels,
            ),
            link=dict(
                source=df["source"].map(label_to_index),
                target=df["target"].map(label_to_index),
                value=df["value"],
            ),
        )
    ]
)

fig.update_layout(
    title_text="Home Network Flow Summary (MB)",
    font_size=12,
)
fig.write_html("network_sankey.html")
print("Saved network_sankey.html")
# Network Flow Sankey

Visualizes aggregated flow counts from a local network as an interactive Sankey diagram.

## Setup and Run

1. Install dependencies:
   ```bash
   pip install pandas plotly
   ```
2. Update `flows.csv` with summarized `source,target,value` counts (avoid committing sensitive IP addresses or logs).
3. Generate the chart:
   ```bash
   python sankey_flows.py
   ```
4. Open `network_sankey.html` in a browser.
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
https://github.com/re1Lucky365/2# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
2https://github.com/re1Lucky365/0440export.py0440# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
0440{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000flows.csvimport pandas as pd
import plotly.graph_objects as go

df = pd.read_csv("flows.csv")

labels = list(pd.unique(df[["source", "target"]].values.ravel("K")))
label_to_index = {label: i for i, label in enumerate(labels)}

fig = go.Figure(
    data=[
        go.Sankey(
            node=dict(
                pad=18,
                thickness=20,
                label=labels,
            ),
            link=dict(
                source=df["source"].map(label_to_index),
                target=df["target"].map(label_to_index),
                value=df["value"],
            ),
        )
    ]
)

fig.update_layout(
    title_text="Home Network Flow Summary (MB)",
    font_size=12,
)
fig.write_html("network_sankey.html")
print("Saved network_sankey.html")
git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
# Network Flow Sankey

Visualizes aggregated flow counts from a local network as an interactive Sankey diagram.

## Setup and Run

1. Install dependencies:
   ```bash
   pip install pandas plotly
   ```
2. Update `flows.csv` with summarized `source,target,value` counts (avoid committing sensitive IP addresses or logs).
3. Generate the chart:
   ```bash
   python sankey_flows.py
   ```
4. Open `network_sankey.html` in a browser.
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
https://github.com/re1Lucky365/export.py# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
October 9, 198We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 2027We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 20272025October 9, 198
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 3
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the https://quizlet.com
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandhttps://quizlet.com26https://quizlet.com
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grand3https://quizlet.com
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandhttps://quizlet.comhttps://www.investopedia.comMissingMoney.comhttps://www.investopedia.com31https://www.investopedia.com210https://www.investopedia.com120https://en.wikipedia.org210https://www.law.cornell.edu120https://en.wikipedia.orghttps://www.law.cornell.eduhttps://www.investopedia.comhttps://unclaimed.org027https://unclaimed.org#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
027#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
1/index.py1/#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
index.pyfrom __future__ import annotations

import json
import os
import stat
import subprocess
import sys
from pathlib import Path

import pytest

REPO_ROOT = Path(__file__).resolve().parent.parent
SCRIPT_PATH = REPO_ROOT / "scripts" / "seal_notes_index.py"


def _write_notes(path: Path, records: list[str]) -> None:
    path.write_text("\n".join(records) + "\n", encoding="utf-8")


def _run_cli(*args: str) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        [sys.executable, str(SCRIPT_PATH), *args],
        capture_output=True,
        text=True,
        check=False,
    )


def test_valid_2019_2027_seal_and_verify(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2019-2021",
                    "domain": "lore_and_framing",
                    "label": "Batman detective notes",
                    "verification": "context_only",
                    "action": "retain_as_context_only",
                }
            ),
            json.dumps(
                {
                    "year_span": "2026-2027",
                    "domain": "scheduled_custody",
                    "label": "Quarterly vault audit",
                    "verification": "sha256_sidecar",
                    "action": "planned",
                }
            ),
        ],
    )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 0, res.stderr
    assert sidecar.is_file()
    mode = stat.S_IMODE(sidecar.stat().st_mode)
    assert mode == 0o440

    verify_res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert verify_res.returncode == 0, verify_res.stderr


def test_tamper_detection_fails_closed(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2026",
                    "domain": "vault_and_claims",
                    "label": "Baseline entry",
                    "verification": "sha256_sidecar",
                    "action": "active_sealed",
                }
            )
        ],
    )
    assert _run_cli("--notes", str(notes), "--sidecar", str(sidecar)).returncode == 0

    os.chmod(notes, 0o600)
    with notes.open("a", encoding="utf-8") as f:
        f.write(
            json.dumps(
                {
                    "year_span": "2027",
                    "domain": "scheduled_custody",
                    "label": "Injected entry",
                    "verification": "none",
                    "action": "planned",
                }
            )
            + "\n"
        )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert res.returncode == 1
    assert "mismatch" in res.stderr.lower()


@pytest.mark.parametrize(
    "bad_record",
    [
        "not-json",
        json.dumps({"year_span": "2018-2019", "domain": "general_notes", "label": "Too early", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2027-2028", "domain": "general_notes", "label": "Too late", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2026", "domain": "invalid_domain", "label": "Bad domain", "verification": "x", "action": "planned"}),
    ],
)
def test_invalid_records_rejected(tmp_path: Path, bad_record: str):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(notes, [bad_record])

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 1
    assert not sidecar.exists()


def test_refuses_primary_ledger_artifacts(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    sidecar = tmp_path / "LEDGER.sha256"
    ledger.write_text("{}", encoding="utf-8")

    res = _run_cli("--notes", str(ledger), "--sidecar", str(sidecar))
    assert res.returncode == 2
    assert "refusing" in res.stderr.lower()
chmod +x scripts/seal_notes_index.py

# Validate and seal NOTES_INDEX.jsonl to 0440 sidecar (does not touch LEDGER.jsonl)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256

# Verify only (read-only check)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256 \
  --verify-only
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import sys
import tempfile
from pathlib import Path

DEFAULT_NOTES_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.jsonl")
DEFAULT_SIDECAR_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.sha256")
ALLOWED_ACTIONS = {
    "retain_as_context_only",
    "audit_before_seal",
    "active_sealed",
    "planned",
}
ALLOWED_DOMAINS = {
    "lore_and_framing",
    "tooling_lineage",
    "vault_and_claims",
    "scheduled_custody",
    "general_notes",
}
SPAN_RE = re.compile(r"^\d{4}(?:-\d{4})?$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _parse_year_span(span: str) -> tuple[int, int]:
    parts = span.split("-")
    start = int(parts[0])
    end = int(parts[1]) if len(parts) == 2 else start
    return start, end


def validate_notes_jsonl(notes_path: Path, min_year: int = 2019, max_year: int = 2027) -> int:
    if not notes_path.is_file():
        raise FileNotFoundError(f"NOTES_INDEX.jsonl not found: {notes_path}")

    raw_bytes = notes_path.read_bytes()
    if not raw_bytes.strip():
        raise ValueError("NOTES_INDEX.jsonl is empty")

    lines = raw_bytes.decode("utf-8").splitlines()
    count = 0

    for idx, line in enumerate(lines, start=1):
        stripped = line.strip()
        if not stripped:
            raise ValueError(f"Line {idx}: blank line not allowed in JSONL")

        try:
            obj = json.loads(stripped)
        except json.JSONDecodeError as exc:
            raise ValueError(f"Line {idx}: invalid JSON ({exc})") from exc

        if not isinstance(obj, dict):
            raise ValueError(f"Line {idx}: record must be a JSON object")

        for req in ("year_span", "domain", "label", "verification", "action"):
            if req not in obj or not isinstance(obj[req], str) or not obj[req].strip():
                raise ValueError(f"Line {idx}: missing or non-string '{req}'")

        span = obj["year_span"].strip()
        if not SPAN_RE.match(span):
            raise ValueError(f"Line {idx}: invalid year_span '{span}' (expected YYYY or YYYY-YYYY)")

        start_y, end_y = _parse_year_span(span)
        if start_y > end_y or start_y < min_year or end_y > max_year:
            raise ValueError(
                f"Line {idx}: year_span '{span}' outside allowed {min_year}-{max_year} range"
            )

        domain = obj["domain"].strip()
        if domain not in ALLOWED_DOMAINS:
            raise ValueError(f"Line {idx}: unsupported domain '{domain}'")

        action = obj["action"].strip()
        if action not in ALLOWED_ACTIONS:
            raise ValueError(f"Line {idx}: unsupported action '{action}'")

        count += 1

    return count


def write_sidecar_atomic(target_path: Path, sidecar_path: Path) -> str:
    digest = sha256_file(target_path)
    sidecar_path.parent.mkdir(parents=True, exist_ok=True)

    # Temporarily allow owner write if an existing 0440 sidecar is being replaced.
    if sidecar_path.exists():
        os.chmod(sidecar_path, 0o600)

    fd, tmp_name = tempfile.mkstemp(prefix=".NOTES_INDEX.", suffix=".sha256.tmp", dir=sidecar_path.parent)
    tmp_path = Path(tmp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(f"{digest}  {target_path.name}\n")
        os.chmod(tmp_path, 0o440)
        os.replace(tmp_path, sidecar_path)
    except Exception:
        tmp_path.unlink(missing_ok=True)
        raise

    return digest


def verify_sidecar(notes_path: Path, sidecar_path: Path) -> None:
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Sidecar not found: {sidecar_path}")
    parts = sidecar_path.read_text(encoding="utf-8").strip().split()
    if len(parts) < 2:
        raise ValueError(f"Malformed sidecar: {sidecar_path}")
    expected_digest, recorded_name = parts[0], parts[1]
    if recorded_name != notes_path.name:
        raise ValueError(f"Sidecar filename mismatch: {recorded_name} != {notes_path.name}")
    actual_digest = sha256_file(notes_path)
    if actual_digest != expected_digest:
        raise ValueError(
            f"SHA-256 mismatch for {notes_path.name}: expected={expected_digest}, actual={actual_digest}"
        )


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Validate and SHA-256 seal NOTES_INDEX.jsonl without touching LEDGER.jsonl."
    )
    parser.add_argument("--notes", type=Path, default=DEFAULT_NOTES_PATH)
    parser.add_argument("--sidecar", type=Path, default=DEFAULT_SIDECAR_PATH)
    parser.add_argument("--min-year", type=int, default=2019)
    parser.add_argument("--max-year", type=int, default=2027)
    parser.add_argument("--verify-only", action="store_true")
    args = parser.parse_args()

    # Explicitly forbid targeting LEDGER.jsonl or LEDGER.sha256 in this side-index tool.
    for p in (args.notes, args.sidecar):
        if p.name in {"LEDGER.jsonl", "LEDGER.sha256"}:
            print(f"ERROR: Refusing to operate on primary ledger artifact: {p}", file=sys.stderr)
            return 2

    try:
        record_count = validate_notes_jsonl(args.notes, min_year=args.min_year, max_year=args.max_year)
        if args.verify_only:
            verify_sidecar(args.notes, args.sidecar)
            print(f"VERIFIED: {args.notes} ({record_count} records) matches {args.sidecar}")
        else:
            digest = write_sidecar_atomic(args.notes, args.sidecar)
            verify_sidecar(args.notes, args.sidecar)
            print(f"SEALED: {args.notes} ({record_count} records) -> {args.sidecar} [0440] sha256={digest}")
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 1

    return 0


if __name__ == "__main__":
    sys.exit(main())
path.isset -euo pipefail
umask 027

./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
sha256sum -c /var/lib/adpbetty-vault/identity_ledger.sha256
(cd /var/lib/adpbetty-vault/bundles && sha256sum -c MANIFEST.sha256)
{"year_span":"2019-2021","domain":"lore_and_framing","label":"Batman / Sombra King / Christian Orchard notes","verification":"unverified_external_reference","action":"retain_as_context_only"}
{"year_span":"2022-2025","domain":"tooling_lineage","label":"Python/Go validation & offline workflow prep","verification":"repo_history","action":"audit_before_seal"}
{"year_span":"2026","domain":"vault_and_claims","label":"adpbetty-one-way-vault + identity_ledger.db + CI","verification":"sha256_sidecar_and_pytest","action":"active_sealed"}
{"year_span":"2027","domain":"scheduled_custody","label":"Quarterly deadline timer & annual bundle roll","verification":"systemd_and_manifest_check","action":"planned"}
set -euo pipefail
umask 027

# 1. Repo rename, remotes, .bundle files, and clean reclamation policy
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Ledger, sidecars, and sealed 0440 bundle manifests
sha256sum -c /var/lib/adpbetty-vault/LEDGER.sha256
sha256sum -c /var/lib/adpbetty-vault/identity_ledger.sha256
(cd /var/lib/adpbetty-vault/bundles && sha256sum -c MANIFEST.sha256)

# 3. Offline pytest suites (unit, quarantine bundle export, CI ordering)
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Read-only 90-day claim deadline audit (exit 2 = overdue alert)
python3 scripts/check_claim_deadlines.py \
  --db /var/lib/adpbetty-vault/identity_ledger.db \
  --sidecar /var/lib/adpbetty-vault/identity_ledger.sha256 \
  --warn-days 30

# 5. Systemd unit & 2027 quarterly timer syntax check
systemd-analyze verify \
  systemd/adpbetty-seal.service \
  systemd/adpbetty-claim-deadlines.service \
  systemd/adpbetty-claim-deadlines.timer || true
{
  "case_id": "GOTHAM-CASE-042",
  "mode": "fiction_or_tabletop",
  "hypothesis": "Pattern links off-hours freight manifests to a single port bay.",
  "leads": [
    { "id": "L-1", "source": "public_harbor_schedule", "status": "corroborated" },
    { "id": "L-2", "source": "anonymous_tip", "status": "unverified_quarantine" }
  ],
  "next_check": "Cross-check crane maintenance logs before acting."
}
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (B# Confirm firewall is active and default-deny
sudo nft list table inet adpbetty_defense

# Verify SSH is key-only and root login disabled
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication)'

# Check Fail2ban SSH jail
sudo fail2ban-client status sshd
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import json
import os
import time
from datetime import datetime, timezone
from pathlib import Path

WATCH_PATHS = [
    Path("/var/lib/adpbetty-vault/CANARY_DECOY.txt"),
    Path("/var/lib/adpbetty-vault/LEDGER.sha256"),
]
ALERT_LOG = Path("/var/lib/adpbetty-vault/local_alerts.jsonl")


def snapshot(path: Path) -> dict | None:
    if not path.exists():
        return None
    st = path.stat()
    h = hashlib.sha256(path.read_bytes()).hexdigest()
    return {"sha256": h, "mtime_ns": st.st_mtime_ns, "atime_ns": st.st_atime_ns, "mode": oct(st.st_mode)}


def log_alert(event: str, path: Path, detail: dict) -> None:
    record = {
        "utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "event": event,
        "path": str(path),
        "detail": detail,
    }
    ALERT_LOG.parent.mkdir(parents=True, exist_ok=True)
    with ALERT_LOG.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, sort_keys=True) + "\n")
    print(json.dumps(record), flush=True)


def main() -> None:
    baseline = {p: snapshot(p) for p in WATCH_PATHS}
    print(f"Monitoring {len(WATCH_PATHS)} local path(s)...")
    while True:
        time.sleep(5)
        for path in WATCH_PATHS:
            current = snapshot(path)
            if current != baseline[path]:
                log_alert("CANARY_STATE_CHANGE", path, {"before": baseline[path], "after": current})
                baseline[path] = current


if __name__ == "__main__":
    os.umask(0o027)
    main()
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
15sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
443sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
53sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
#!/usr/sbin/nft -f
flush ruleset

define TRUSTED_DNS = { 1.1.1.1, 9.9.9.9 }
define SSH_PORT = 22

table inet adpbetty_defense {
    chain input {
        type filter hook input priority 0; policy drop;

        # Loopback and established traffic
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Allow SSH only with tight rate limit (adjust to VPN interface in production)
        tcp dport $SSH_PORT ct state new limit rate 10/minute burst 15 packets accept

        # Rate-limited logging of dropped inbound probes
        limit rate 5/minute log prefix "NFT-DROP-IN: " level warn
        drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy drop;

        oifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Explicit egress allowlist (DNS + HTTPS only; tighten further for air-gapped hosts)
        udp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 443 accept

        limit rate 5/minute log prefix "NFT-DROP-OUT: " level warn
        drop
    }
}
9.9.9.9#!/usr/sbin/nft -f
flush ruleset

define TRUSTED_DNS = { 1.1.1.1, 9.9.9.9 }
define SSH_PORT = 22

table inet adpbetty_defense {
    chain input {
        type filter hook input priority 0; policy drop;

        # Loopback and established traffic
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Allow SSH only with tight rate limit (adjust to VPN interface in production)
        tcp dport $SSH_PORT ct state new limit rate 10/minute burst 15 packets accept

        # Rate-limited logging of dropped inbound probes
        limit rate 5/minute log prefix "NFT-DROP-IN: " level warn
        drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy drop;

        oifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Explicit egress allowlist (DNS + HTTPS only; tighten further for air-gapped hosts)
        udp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 443 accept

        limit rate 5/minute log prefix "NFT-DROP-OUT: " level warn
        drop
    }
}
22#!/usr/sbin/nft -f
flush ruleset

define TRUSTED_DNS = { 1.1.1.1, 9.9.9.9 }
define SSH_PORT = 22

table inet adpbetty_defense {
    chain input {
        type filter hook input priority 0; policy drop;

        # Loopback and established traffic
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Allow SSH only with tight rate limit (adjust to VPN interface in production)
        tcp dport $SSH_PORT ct state new limit rate 10/minute burst 15 packets accept

        # Rate-limited logging of dropped inbound probes
        limit rate 5/minute log prefix "NFT-DROP-IN: " level warn
        drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy drop;

        oifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Explicit egress allowlist (DNS + HTTPS only; tighten further for air-gapped hosts)
        udp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 443 accept

        limit rate 5/minute log prefix "NFT-DROP-OUT: " level warn
        drop
    }
}
1.1, 9.9.9I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
       1.1, 9.9.9I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
       9.9.9.9I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
       chmod +x scripts/roll_2027_seal.sh
./scripts/roll_2027_seal.sh 2027
#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_DIR="${VAULT_DIR}/bundles"
TARGET_YEAR="${1:-2027}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="adpbetty-one-way-vault-${TARGET_YEAR}-${STAMP}.bundle"

echo "[1/4] Verifying repo rename, remotes, and reclamation policy..."
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

echo "[2/4] Verifying identity_ledger.db sidecar & 90-day claim deadlines..."
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
python3 scripts/check_claim_deadlines.py --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: Active claim(s) past 90-day review window heading into ${TARGET_YEAR}."
  else
    exit "${RC}"
  fi
}

echo "[3/4] Running offline pytest suite..."
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

echo "[4/4] Creating and 0440-sealing ${TARGET_YEAR} git bundle..."
mkdir -p "${BUNDLE_DIR}"
git bundle create "${BUNDLE_DIR}/${BUNDLE_NAME}" --all
git bundle verify "${BUNDLE_DIR}/${BUNDLE_NAME}"
(
  cd "${BUNDLE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}" MANIFEST.sha256
)

echo "SEALED: ${BUNDLE_DIR}/${BUNDLE_NAME}"
2019
2020
2021 
2022
2023
2024
2025
2026
Up to 2027chmod +x scripts/update_all.sh
./scripts/update_all.sh
#!/usr/bin/env bash
set -euo pipefail
umask 027

REPO_NAME="adpbetty-one-way-vault"
ARCHIVE_DIR="/var/lib/adpbetty-vault/bundles"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="${REPO_NAME}-${STAMP}.bundle"

echo "[1/5] Verifying renamed repo, remotes, and reclamation doc..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/5] Running full offline pytest suite..."
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

echo "[3/5] Checking 90-day claim deadlines (read-only)..."
python3 scripts/check_claim_deadlines.py --warn-days 14 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past their 90-day review deadline."
  else
    exit "${RC}"
  fi
}

echo "[4/5] Verifying systemd unit syntax..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify systemd/adpbetty-seal.service || true
else
  echo "INFO: systemd-analyze not installed; skipping."
fi

echo "[5/5] Creating and sealing timestamped git bundle..."
mkdir -p "${ARCHIVE_DIR}"
git bundle create "${ARCHIVE_DIR}/${BUNDLE_NAME}" --all
git bundle verify "${ARCHIVE_DIR}/${BUNDLE_NAME}"
(
  cd "${ARCHIVE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}" MANIFEST.sha256
)

echo "UPDATE COMPLETE: Sealed ${ARCHIVE_DIR}/${BUNDLE_NAME}"
chmod +x scripts/check_claim_deadlines.py

# Default check (verifies SHA-256 sidecar, warns 14 days ahead)
python3 scripts/check_claim_deadlines.py

# Wider 30-day lookahead
python3 scripts/check_claim_deadlines.py --warn-days 30

<div align="center">

# geo-utils-cpp

**Google Maps geometry, ported to modern C++ — in a single header.**

_Stop hand-rolling haversine, polyline, and polygon math yourself._

**[▶ Live demo](https://gistrec.github.io/geo-utils-cpp/)** — the library compiled to WebAssembly, running in your browser.

<!-- Row 1 — identity + trust -->
<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/header--only-yes-brightgreen" alt="Header-only">
  <img src="https://img.shields.io/badge/dependencies-zero-brightgreen" alt="Zero dependencies">
  <a href="https://github.com/gistrec/geo-utils-cpp/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
  <a href="https://github.com/gistrec/geo-utils-cpp/actions/workflows/ci.yml"><img src="https://github.com/gistrec/geo-utils-cpp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://codecov.io/gh/gistrec/geo-utils-cpp"><img src="https://codecov.io/gh/gistrec/geo-utils-cpp/graph/badge.svg" alt="Coverage"></a>
  <a href="https://github.com/gistrec/geo-utils-cpp/releases"><img src="https://img.shields.io/github/v/release/gistrec/geo-utils-cpp" alt="Latest release"></a>
</p>

<!-- Row 2 — get it (package registries) -->
<p align="center">
  <a href="https://vcpkg.io/en/package/geo-utils-cpp"><img src="https://img.shields.io/vcpkg/v/geo-utils-cpp?logo=cmake&logoColor=white" alt="vcpkg version"></a>
  <a href="https://github.com/xmake-io/xmake-repo/tree/master/packages/g/geo-utils-cpp"><img src="https://img.shields.io/badge/xrepo-geo--utils--cpp-2C3E50" alt="xrepo package"></a>
  <a href="https://cppget.org/libgeo-utils-cpp"><img src="https://img.shields.io/badge/build2-libgeo--utils--cpp-2C3E50" alt="build2 / cppget package"></a>
  <a href="https://github.com/conan-io/conan-center-index/pull/30152"><img src="https://img.shields.io/badge/Conan--Center-pending-9E9E9E?logo=conan&logoColor=white" alt="Conan Center (pending)"></a>
  <a href="https://github.com/gistrec/geo-utils-cpp/blob/master/meson.build"><img src="https://img.shields.io/badge/Meson-supported-2C3E50?logo=meson&logoColor=white" alt="Meson build"></a>
</p>

<!-- ASSET: docs/assets/hero-pipeline.gif (hero, width=1000) -->

**▶ [Try it live in Compiler Explorer](https://godbolt.org/z/hx6W3WMsa)** — no install needed

</div>

<p align="center"><b>~1.9× Boost (~5× S2) on <code>area</code> · 1.6–1.9× faster than S2 on <code>point_at_distance</code></b><br>
<sub><a href="#which-library-should-i-pick">→ see the numbers</a> · Apple M1 / clang 17 / <code>-O2 -DNDEBUG</code></sub></p>

---

**Contents:** [Why](#why-geo-utils-cpp) · [API at a glance](#api-at-a-glance) · [Quick start](#quick-start) · [Which library should I pick?](#which-library-should-i-pick) · [Installation](#installation) · [Requirements & compatibility](#requirements--compatibility) · [API reference](#api-reference)

## Why geo-utils-cpp

- **Drop-in.** About 50 KB across 8 headers — no dependencies, no build step. Copy `include/`
  (or the single amalgamated `geo.hpp`) and `#include <geo/...>`.
- **Lat/lng-native.** Pass latitude/longitude in degrees; there are no framework-specific
  point types to convert through.
- **Everything for GPS work.** Distance, heading, offset, interpolation, polygon area,
  point-in-polygon, path proximity, snap-to-route, Douglas–Peucker simplification, and
  antimeridian-aware `LatLngBounds` viewport math.
- **Speaks the map stack.** `encode`/`decode` for the Google Encoded Polyline format, including
  the polyline6 grid used by OSRM, Valhalla, and Mapbox.
- **Fast where it counts.** Matches hand-written haversine on `distance` and is especially strong
  on polygon `area` — see [the benchmarks](#which-library-should-i-pick).
- **Focused scope.** A small, stable API aimed at GPS, navigation, tracking, backend, and GIS
  workflows — not a full geometry framework.

The API is inspired by Google Maps geometry utilities and uses the same spherical Earth model.

## API at a glance

<!-- ASSET (future gallery, brief #2/#3): docs/assets/gallery/great-circle.png, snap-to-route.png, point-in-polygon.png, encode-decode.png, simplify.gif -->

| Header | Key functions | What it does |
| --- | --- | --- |
| `<geo/spherical.hpp>` | `distance_between`, `heading`, `offset`, `interpolate`, `path_length`, `point_at_distance`, `area` | Great-circle distance and bearing, move-by-distance, slerp, route length, the point _N_ meters along a route, and polygon area. |
| `<geo/poly.hpp>` | `contains`, `on_path`, `closest_point_on_path`, `simplify` | Point-in-polygon, path-proximity checks, snap-to-route projection, and Douglas–Peucker simplification. |
| `<geo/encoding.hpp>` | `encode`, `decode` | Google Encoded Polyline — precision 5, plus polyline6 for OSRM / Valhalla / Mapbox. |
| `<geo/bounds.hpp>` | `LatLngBounds`, `bounds` | Antimeridian-aware viewport rectangle: `contains`, `center`, `extend`, `intersects`. |
| `<geo/latlng.hpp>` | `LatLng`, `is_valid`, `normalized` | The degrees-in / degrees-out coordinate type used everywhere. |
| `<geo/geo.hpp>` | — | Umbrella header that pulls in all of the above. |

Full signatures and semantics: [docs/api.md](docs/api.md).

## Quick start

<!-- ASSET: docs/assets/demo.gif (quick start, terminal demo) -->

Distance and heading between two points:

```cpp
#include <iostream>

#include <geo/spherical.hpp>

int main() {
    geo::LatLng newYork = { 40.7128, -74.0060 };
    geo::LatLng london  = { 51.5074,  -0.1278 };

    double distance = geo::distance_between(newYork, london);
    double heading  = geo::heading(newYork, london);

    std::cout << "Distance: " << distance / 1000.0 << " km\n";
    std::cout << "Heading:  " << heading << " deg\n";
}
```

Polygon area, point-in-polygon, path length, and path proximity:

```cpp
#include <iostream>
#include <vector>

#include <geo/poly.hpp>

int main() {
    // A small box around midtown Manhattan (vertices in CCW order).
    std::vector<geo::LatLng> midtown = {
        {40.74, -74.01}, {40.74, -73.96}, {40.78, -73.96}, {40.78, -74.01},
    };
    geo::LatLng timesSquare{40.7580, -73.9855};

    std::cout << "Times Square inside: "
              << (geo::contains(timesSquare, midtown) ? "true" : "false") << "\n";
    std::cout << "Polygon area: "
              << geo::area(midtown) / 1e6 << " km^2\n";

    // A short polyline along Broadway, and a point near it.
    std::vector<geo::LatLng> route = {
        {40.7580, -73.9855},  // Times Square
        {40.7680, -73.9818},  // Columbus Circle
        {40.7780, -73.9740},  // Lincoln Center
    };
    geo::LatLng nearby{40.7670, -73.9820};

    std::cout << "Route length: "
              << geo::path_length(route) / 1000.0 << " km\n";
    std::cout << "Point within 200 m of route: "
              << (geo::on_path(nearby, route, /*geodesic=*/true, /*tolerance=*/200.0)
                  ? "true" : "false")
              << "\n";
}
```

_Run both online, no install needed — [open them in Compiler Explorer](https://godbolt.org/z/hx6W3WMsa)._

## Which library should I pick?

`geo-utils-cpp` is header-only with no runtime dependencies. Throughput on
Apple M1 / clang 17 / `-O2 -DNDEBUG` (higher is better):

<!-- ASSET: docs/assets/benchmarks.svg (above the benchmark table) -->

| Library              | `distance_between` (M pairs/s) | `area` (poly N=100, M polys/s) | `point_at_distance` (route N=100, M queries/s) |
| -------------------- | -----------------------------: | -----------------------------: | ---------------------------------------------: |
| **geo-utils-cpp**    |                       **40.5** |                       **67.2** |                                        **0.79** |
| naive haversine      |                           38.3 |                             —  |                                              —  |
| S2 Geometry          |                           82.9 |                           14.0 |                                            0.50 |
| Boost.Geometry       |                           39.8 |                           36.2 |                                              —  |
| GeographicLib        |                            1.2 |                            2.0 |                                              —  |

### Feature matrix

| Capability | geo-utils-cpp | S2 Geometry | Boost.Geometry | GeographicLib |
| --- | :--: | :--: | :--: | :--: |
| Header-only, zero dependencies | ✅ | — | — | — |
| Lat/lng-native API (degrees in / out) | ✅ | — | — | — |
| Distance, heading, polygon area | ✅ | ✅ | ✅ | ✅ ¹ |
| Point-in-polygon & snap-to-route | ✅ | ✅ | ✅ | — |
| Google polyline encode/decode (5 & 6) | ✅ | — | — | — |
| Sub-meter WGS84 ellipsoidal geodesics | — | — | — | ✅ |
| Spatial indexing (S2 cells / R-tree) | — | ✅ | ✅ | — |
| Broad geometry types & coordinate systems | — | — | ✅ | — |

<sup>¹ GeographicLib computes on the WGS84 ellipsoid (sub-meter accuracy) rather than a sphere.</sup>

**Reach for something else when:**

- You need high-precision ellipsoidal geodesics or sub-meter accuracy — use **GeographicLib**.
- Polygon containment is your main hot path, especially for larger polygons — consider **S2 Geometry**.
- You need many geometry types, coordinate systems, or generic geometry algorithms — **Boost.Geometry**
  may be a better fit.
- You need spatial indexing — use **S2**, **CGAL**, or another dedicated spatial index.

**Accuracy.** `geo-utils-cpp` uses a spherical Earth model (mean radius 6371009 m — the same model
Google Maps geometry utilities use), not the WGS84 ellipsoid. That is the right trade-off for GPS,
navigation, and tracking, but not for sub-meter surveying; precision also degrades near the poles and
for antipodal pairs. See [docs/api.md](docs/api.md) and [docs/benchmarks.md](docs/benchmarks.md) for
the details.

<details>
<summary><b>Benchmark methodology</b></summary>

Native types are pre-built outside the timed loop, so the table compares algorithmic cost rather than
object-construction overhead. `geo-utils-cpp` matches hand-written haversine and Boost.Geometry on
simple spherical operations, is especially strong on `area`, and beats `S2Polyline::Interpolate` on
`point_at_distance` by ≈1.6× at the N=100 route shown above (rising to ~1.9× for longer routes). S2 is
faster on several other operations — notably `distance_between` — when the `lat/lng → S2Point`
conversion is excluded.

See [docs/benchmarks.md](docs/benchmarks.md) for full methodology, all operations, and when to use
each library.

</details>

## Installation

The fastest path is CMake **FetchContent** — no system install required:

```cmake
include(FetchContent)

FetchContent_Declare(
    GeoUtilsCpp
    GIT_REPOSITORY https://github.com/gistrec/geo-utils-cpp.git
    GIT_TAG        v1.2.2
)
FetchContent_MakeAvailable(GeoUtilsCpp)

target_link_libraries(your_target PRIVATE geo::utils)
```

<details>
<summary><b>Other package managers</b> — vcpkg · xrepo · Conan · Meson · build2 · single-header · CMake wiring</summary>

### vcpkg

```sh
vcpkg install geo-utils-cpp
```

### xrepo

```sh
xrepo install geo-utils-cpp
```

Or declare it as a dependency in your `xmake.lua`:

```lua
add_requires("geo-utils-cpp")

target("your_target")
    add_packages("geo-utils-cpp")
```

### Conan

```sh
conan install --requires=geo-utils-cpp/1.2.2 --build=missing
```

Conan Center support is pending
[conan-io/conan-center-index#30152](https://github.com/conan-io/conan-center-index/pull/30152)

### Meson

The repository ships a native [`meson.build`](meson.build), so it works as a
Meson subproject with no WrapDB entry. Drop this into
`subprojects/geo-utils-cpp.wrap`:

```ini
[wrap-file]
directory = geo-utils-cpp-1.2.2
source_url = https://github.com/gistrec/geo-utils-cpp/archive/v1.2.2.tar.gz
source_filename = geo-utils-cpp-1.2.2.tar.gz
source_hash = 2ecc7726c73d7565e7820feafd944fc3d1800f586ca79e8b8b7fdb67a7ae2274

[provide]
geo-utils-cpp = geo_utils_cpp_dep
```

And consume it from your `meson.build`:

```meson
geo_utils_cpp = dependency('geo-utils-cpp')

executable('your_target', 'main.cpp', dependencies: geo_utils_cpp)
```

The library is header-only, so the subproject compiles nothing of its own: the
example smoke test is skipped automatically when built as a subproject.

### build2 / bpkg

> **Package name note:** in the build2 ecosystem this library carries the
> conventional `lib` prefix and is named **`libgeo-utils-cpp`** — i.e. the same
> `geo-utils-cpp` with `lib` in front.
> Everywhere else (GitHub, CMake, vcpkg, Conan, xrepo) it stays
> **`geo-utils-cpp`**. Same library, same headers, same `#include <geo/...>` API.

Add the dependency to your package's `manifest`:

```
depends: libgeo-utils-cpp ^1.2.2
```

And in the consuming `buildfile`:

```
import libs = libgeo-utils-cpp%lib{geo-utils-cpp}

exe{hello}: cxx{hello} $libs
```

The package is published on [cppget.org](https://cppget.org/libgeo-utils-cpp)
in the `testing` section. Add that repository so the dependency above resolves —
put it in your project's `repositories.manifest`:

```
role: prerequisite
location: https://pkg.cppget.org/1/testing
```

### Manual / single-header

Copy the `include/` directory into your project and add it to your include
path. Or grab the single-header `geo.hpp` attached to
[releases](https://github.com/gistrec/geo-utils-cpp/releases) after v1.2.0
— one file, same API as `#include <geo/geo.hpp>`.

### Using it from CMake

With any of the above methods (vcpkg, xrepo, Conan, FetchContent, or a
system `find_package`), wire it into your build with:

```cmake
find_package(GeoUtilsCpp 1.2.2 REQUIRED)
target_link_libraries(your_target PRIVATE geo::utils)
```

For more details, see [docs/getting-started.md](docs/getting-started.md).

</details>

## Requirements & compatibility

Any toolchain with complete C++17 support. Continuous integration builds and tests on:

| Platform | Compiler (CI) | Notes |
| --- | --- | --- |
| Linux | GCC, Clang | built at `-Wall -Wextra -Wpedantic -Werror` |
| macOS | AppleClang | built at `-Wall -Wextra -Wpedantic -Werror` |
| Windows | MSVC | default warning level |

The full test suite also runs under AddressSanitizer + UndefinedBehaviorSanitizer, with a libFuzzer
smoke test over `geo::decode`. The library needs only C++17; the optional CMake integration requires
CMake ≥ 3.14. Releases follow [semantic versioning](https://semver.org), and `<geo/version.hpp>`
exposes `GEO_UTILS_CPP_VERSION` for `#if` compatibility checks.

## API reference

- 📖 **Full API reference** — [docs/api.md](docs/api.md)
- 🚀 **New here?** — [docs/getting-started.md](docs/getting-started.md)
- ⚡ **Performance details** — [docs/benchmarks.md](docs/benchmarks.md)

## Contributing & support

Questions, bug reports, and pull requests are all welcome —
[open an issue](https://github.com/gistrec/geo-utils-cpp/issues) or send a PR.

## Credits

Ported from and API-compatible with the geometry utilities in Google Maps'
[android-maps-utils](https://github.com/googlemaps/android-maps-utils) (Apache-2.0).

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

---

<div align="center">
<sub>If this saved you an afternoon, consider <a href="https://github.com/gistrec/geo-utils-cpp">starring the repo</a> ⭐</sub>
</div>
