This page provides general information on U.S. export control considerations for [Apache Software Foundation](/foundation/) products and preserves the Foundation's [historical product classification archive](#matrix).

ASF projects and PMCs should consult [Handling Cryptography within an ASF Release](/legal/crypto.html) for internal release guidance.

# Exporting ASF Products {#exporting}

[The Apache Software Foundation (ASF)](/foundation/) is a 501(c)(3) nonprofit charity based in the United States of America. All of our products are developed through public online collaboration and distributed from servers within the U.S. As a result, U.S. export control laws and regulations may be relevant when parties export, re-export, bundle, or embed ASF software.

The [Bureau of Industry and Security (BIS)](https://www.bis.gov/), a branch of the U.S. Department of Commerce, administers the [Export Administration Regulations (EAR)](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C). Under [15 CFR 742.15(b)](https://www.ecfr.gov/current/title-15/section-742.15) (as amended by BIS in March 2021) and [15 CFR 734.7(b)](https://www.ecfr.gov/current/title-15/section-734.7), publicly available open-source encryption source code using standard cryptography (and corresponding publicly available compiled object code) is **not subject to the EAR** upon publication, and there is no longer any need to send email notification to BIS or the NSA for such code. Email notification under 15 CFR 742.15(b)(2) remains required only for publicly available source code implementing "non-standard cryptography" as defined in [15 CFR Part 772](https://www.ecfr.gov/current/title-15/part-772).

This page is not legal advice and is no substitute for understanding applicable export regulations. The ASF provides open-source software "as is" under its licenses, is not a commercial vendor, and cannot provide export classifications for non-U.S. jurisdictions (such as EU dual-use classifications) or project-specific compliance certifications. Exporters and downstream distributors remain responsible for determining and complying with all export laws applicable in their jurisdictions.

## Embargoed Destinations {#embargoed}

You may **not** export or re-export, either directly or indirectly, ASF software or technical data in violation of U.S. embargoes or trade sanctions, unless formally authorized by the U.S. Government. Embargoed destinations and the scope of restricted items change over time. For current information on U.S. embargoed and sanctioned countries, see the [BIS Export Administration Regulations](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C) and [U.S. Treasury OFAC Sanctions Programs](https://ofac.treasury.gov/sanctions-programs-and-country-information).

## Denied Parties Lists {#denied}

U.S. export regulations restrict transactions with prohibited end users and entities. For current U.S. Government screening lists, see the [Consolidated Screening List](https://www.trade.gov/consolidated-screening-list), which includes the [OFAC Specially Designated Nationals (SDN) List](https://ofac.treasury.gov/specially-designated-nationals-and-blocked-persons-list-sdn-human-readable-lists) and the Commerce Department's Entity and Denied Persons Lists.

# ASF Product Classification Matrix (Historical Archive) {#matrix}

The Apache Software Foundation (ASF) makes NO WARRANTY or representation that the information contained in the ASF Product Classification Matrix is accurate, current, or complete. It is your obligation as the exporter to comply with the current applicable requirements of United States and local export rules and regulations. Any use of such information by you is without recourse to the ASF and is at your own risk. The ASF is in no way responsible for any damages, whether direct, consequential, incidental, or otherwise, that you suffer as a result of using or relying upon such information for any purpose.

**Archive notice:** This matrix was originally maintained to provide source code URLs for pre-2021 BIS Section 742.15(b) notification emails. Following the March 2021 BIS rule eliminating email notification requirements for publicly available standard cryptography, Apache projects using standard cryptography are no longer required to add or update entries here. Existing entries below are preserved as a historical archive for compatibility with prior references and notifications; new entries are added by ASF Legal Affairs only if a project implements non-standard cryptography requiring a BIS notification URL under 15 CFR 742.15(b)(2).

Historically, ASF products that included or were designed to use encryption were listed below under ECCN 5D002 to reference the publicly available exemption in EAR Section 742.15(b), while products not listed or marked "Not determined" were not classified in this table. Exporters other than the ASF must independently evaluate how current EAR and local regulations apply to their specific distributions.
