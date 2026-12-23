Title: Handling Cryptography within an ASF Release
license: https://www.apache.org/licenses/LICENSE-2.0

[TOC]

## Overview {#overview}

This page provides ASF Legal Affairs guidance for PMCs and committers on U.S. export control requirements for cryptographic functionality in Apache releases. It supersedes the legacy May 2019 guidance previously hosted on `infra.apache.org/crypto.html` and reflects the current U.S. Export Administration Regulations (EAR), administered by the U.S. Department of Commerce Bureau of Industry and Security (BIS).

For downstream users and exporters looking for general export compliance information and the Foundation's historical product classification archive, see [ASF Export Classifications and Source Links](/licenses/exports/).

## Standard cryptography (no BIS notification required) {#standard-cryptography}

In March 2021, BIS amended [15 CFR 742.15(b)](https://www.ecfr.gov/current/title-15/section-742.15) to eliminate email notification requirements for publicly available encryption source code implementing **standard cryptography** (cryptographic algorithms and protocols adopted or approved by recognized international standards bodies such as IETF, NIST, IEEE, or ISO, including AES, TLS/HTTPS, SSH, RSA, and ECDSA).

- Under **15 CFR 742.15(b)(1)**, publicly available (open-source) encryption source code using standard cryptography is **not subject to the EAR** upon publication; there is no longer any need to send email notification to BIS or the NSA for such code.
- Under **[15 CFR 734.7(b)](https://www.ecfr.gov/current/title-15/section-734.7)**, publicly available compiled object code (such as binaries, language packages, or container images) derived from qualifying publicly available source code receives the same treatment.
- One-way cryptographic digests (such as SHA-256) and pure authentication or digital signature verification (such as JWT signature verification) do not trigger data-confidentiality encryption controls in the first place.

**What this means for most ASF projects:** If your project is open source and only implements or calls standard cryptography (whether written in the project or used through public third-party libraries such as OpenSSL, `rustls`, Python `cryptography`, or `asyncssh`), you do **not** need to send a BIS/NSA notification email, add an entry to `/licenses/exports/`, or delay a release for export classification.

## Non-standard cryptography (BIS notification still required) {#non-standard-cryptography}

Under **15 CFR 742.15(b)(2)**, email notification to BIS (`crypt@bis.doc.gov`) and the ENC Encryption Request Coordinator (`enc@nsa.gov`) is still required before or upon public publication if a project provides or performs **non-standard cryptography**, as defined in [15 CFR Part 772](https://www.ecfr.gov/current/title-15/part-772) (proprietary or unpublished cryptographic functionality, including encryption algorithms or protocols not adopted or approved by a duly recognized international standards body and not otherwise published).

If your project plans to implement, include, or distribute non-standard cryptography, contact [legal-discuss@](/foundation/mailinglists.html#foundation-legal) (or `vp-legal@apache.org` if the inquiry is confidential) before committing or releasing the code. Legal Affairs will coordinate recording the source URL on `/licenses/exports/` and submitting the required Section 742.15(b)(2) notification.

## Optional user notices (README vs. NOTICE) {#user-notices}

BIS does not require ASF projects to include an export notice in software distributions. If a PMC chooses to include a brief informational note for users summarizing which cryptographic libraries a release uses, place it in **`README`** rather than **`NOTICE`**. The `NOTICE` file must remain limited to required legal attribution notices under the [Source Header and Copyright Notice Policy](/legal/src-headers.html).

## Relationship to the ASF Exports page {#exports-page}

The [ASF Export Classifications and Source Links](/licenses/exports/) page remains published as the Foundation's general export compliance reference (including U.S. embargoed-destination and denied-party reminders) and preserves pre-2021 product entries as a historical archive for compatibility with existing links and prior BIS notices. Standard-cryptography projects no longer need to update `data/eccn/eccnmatrix.yaml`.

If you are unsure whether a specific cryptographic feature qualifies as standard cryptography or raises an export control question, ask on [legal-discuss@](/foundation/mailinglists.html#foundation-legal) or file a ticket in the [LEGAL Jira project](https://issues.apache.org/jira/browse/LEGAL).
