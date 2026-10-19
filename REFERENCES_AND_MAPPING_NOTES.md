# Sources, mapping method and limits

Reference review date: 2026-10-19. Framework facts are sourced; bank-state claims are illustrative.

- [NIST CSWP 29 — CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29), February 2024: Functions, Categories, Subcategories, Organizational Profiles and Tiers. Outcome summaries here are paraphrases.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final): selected control references; use current catalog updates when implementing. This is not adoption of the entire catalog, selection of a federal baseline, or an authorization to operate.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final): examine/interview/test assessment methods inform the simplified workpapers. These are tailored portfolio steps, not reproductions of complete 53A assessment objectives.
- [NIST informative references](https://www.nist.gov/cyberframework/informative-references): source for checking official relationships. The repository mappings are author-selected partial relationships and are not presented as an official NIST crosswalk.

IA-2 covers organizational users; IA-2(1)/(2) provide MFA enhancements for privileged/nonprivileged accounts. Customer authentication requires separate context and IA-8 consideration; T-001 privileged sampling cannot certify customer MFA. CP-9 supports backups; CP-4 covers exercises; CP-10 supports recovery. SC-28 addresses protection at rest, SC-8 transmission, SC-13 cryptographic protection. CM-8 supports inventory. PR.AA-06 is the primary physical-access outcome; PR.IR-02 addresses environmental threats. AUD-01 is mapped to ID.IM-01/GV.OV-03 rather than treating independent audit as a management-owned risk control.

Mapping is many-to-many and partial. The risk traceability CSV selects a principal outcome; the Profile and catalog add other relevant relationships. Implementers must define control parameters, scope, enhancements and evidence independently. Project policy SLAs, retention assumptions, review frequencies and recovery objectives are proposed bank choices, not NIST-prescribed or statutory requirements. Applicability of banking laws and regulator instructions remains a Legal/Compliance determination.

## Banking realism sources consulted in this revision

- [NIST IR 8286A Rev. 1](https://csrc.nist.gov/pubs/ir/8286/a/r1/final): scenario-based identification and likelihood/impact documentation for enterprise risk management. Applied as method guidance; no copied bank model or quantitative probability is claimed.
- [NIST IR 8286D](https://csrc.nist.gov/pubs/ir/8286/d/upd1/final): BIA informs risk prioritization. Recovery objectives here are fictional design assumptions, not values prescribed by NIST.
- [FFIEC Architecture, Infrastructure, and Operations announcement](https://www.ffiec.gov/news/press-releases/2021/pr-06-30): supports review of financial-institution architecture, infrastructure and operations. This project does not claim examination compliance or reproduce a full examiner checklist.

Provider IDs and all service quantities, control gaps and results are invented. Consult actual applicable regulator instructions and contracts before operational use. Additional controls remain author-selected partial references; no exhaustive official mapping is asserted.
