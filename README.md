# CyberGuard AI — Explainable Cybersecurity Incident Analysis & Response (OWL Ontology)

Course **CF321 – Fundamentals of AI** · Topic: **Knowledge Representation and Reasoning**
All data is fictional. No real attack, scanning or intrusion capability is involved.

---

## 0. Honest status: what was actually executed

| Item | Status |
|---|---|
| `cyberguard.owl` generated (RDF/XML, OWL 2 DL, no SWRL) | ✅ Done (script: `build_ontology.py`) |
| File parses as valid RDF/XML (rdflib) and reloads in a fresh Owlready2 world | ✅ Done |
| Consistency check with **HermiT** (the HermiT build bundled with Owlready2 0.51, a 1.3.x build) | ✅ Done – consistent |
| 18 automated tests incl. 4 "change-a-fact" tests and 2 deliberate-inconsistency tests (`run_tests.py`) | ✅ 18 / 18 pass |
| 12 DL-query expressions evaluated as equivalent class expressions under HermiT (`run_queries.py`) | ✅ Done |
| Opening the file **in the Protégé GUI**, using Protégé's DL Query tab, screenshots | ❌ **Not executed** (no GUI here). Protégé steps below are written from the documented UI; menu labels can differ slightly between Protégé versions. |
| Pellet cross-check | ❌ Failed to start (the Java in my sandbox was too old for Pellet's bundled jars). **Only HermiT results are claimed.** |
| Protégé 5.6's own HermiT (1.4.3) vs. the 1.3.x I ran | Not compared. Expect the same results (only standard OWL 2 DL constructs are used), but you must confirm this when you run it. |

**A real bug found by testing:** my first version typed `incidentDate` as `xsd:date`. HermiT refused to load it because `xsd:date` is **not in the OWL 2 datatype map**. It is now `xsd:dateTime`. (Good point to mention in your defence: DL reasoners only support the OWL 2 datatype map.)

---

## 1. Ontology Architecture

**IRI:** `http://cyberguard.example.org/ontology#` · **Profile:** OWL 2 DL (uses `SubClassOf`, `EquivalentClasses`, `hasValue`, `someValuesFrom`, unions, a datatype-facet restriction, a property chain, inverse/functional properties, disjointness). **No SWRL is used** – everything is plain OWL, so any OWL 2 DL reasoner works.

**Size:** 53 classes (18 are *defined* classes), 13 object properties, 7 data properties, 46 individuals.

### Reasoning pipeline (how knowledge flows)

```
 Evidence facts ──► Attack classification ──► Severity ──► Team + Response actions
 (hasEvidence)      (defined classes)        (defined classes   (SubClassOf ... value,
 + Account          + hasAttackType value     over attack class   + property chain
 + Asset sensitivity                          x asset sensitivity)  affectsAsset o supportedBy)
```

### Modules
| Module | Classes | Role |
|---|---|---|
| A Incident | SecurityIncident and subclasses | what happened (mostly **defined** classes) |
| B Evidence | SecurityEvidence and subclasses | the observed facts that trigger classification |
| C Asset | Asset, AssetSensitivity | what is hit and how sensitive it is |
| D Account | UserAccount, Standard/Administrator | who is involved |
| E Response | SecurityTeam, ResponseAction | who handles it / what to do |
| F Reference | SeverityLevel, AttackType | controlled vocabularies (one named individual per value) |

### Classes I added (and why)
| Added class | Why it is needed |
|---|---|
| `FileEncryptionActivity`, `PhishingEmailReported`, `NetworkTrafficAnomaly` (evidence) | Your list had no evidence that distinguishes *ransomware* from plain malware, or that identifies phishing / network attacks. A defined class needs a distinguishing condition. |
| `RepeatedFailedLogin` (⊑ FailedLogin) | Defined with a **data-range restriction** (`failedLoginCount >= 5`). This is what makes *brute force* inferable. |
| `AttackType` | Range of `hasAttackType`. Lets the reasoner infer a *property value* (not only a class). |
| `CriticalIncident`, `HighSeverityIncident`, `MediumSeverityIncident`, `LowSeverityIncident` | Defined classes that implement severity assessment. |
| `HighSensitivityAsset`, `MediumSensitivityAsset`, `LowSensitivityAsset` | Defined classes ("an asset whose sensitivity is High") so incident rules can say `affectsAsset some HighSensitivityAsset`. |
| `BruteForceOnAdminAccount` | Defined class carrying the *conditional* response "also disable the account". |

### Design decisions you should be able to defend
1. **`SeverityLevel`/`AssetSensitivity`/`AttackType` have one named individual per value** (`Sev_Critical`, `Sens_High`, `AT_Ransomware`…). A class axiom can only *produce* a property value if there is an individual to point at (`hasSeverity value Sev_Critical`).
2. **Incident classes are defined (EquivalentTo), not just asserted.** If I only asserted `INC_001 type RansomwareIncident`, nothing would be *inferred*; I would just be reading my own input back.
3. **The hierarchy is partly inferred.** I deliberately did **not** assert `RansomwareIncident ⊑ MalwareAttack` or `BruteForceIncident ⊑ AccessViolation`. The reasoner derives them from the definitions (see test T1b). Look at the *inferred* hierarchy in Protégé.
4. **`hasSeverity`, `hasAttackType`, `handledBy` are deliberately NOT functional.** A ransomware incident is also malware (2 attack types); a critical incident is handled by SOC *and* IR. Making them functional would make the ontology inconsistent or silently merge individuals.
5. **`hasEvidence` is deliberately NOT inverse-functional.** If it were, two incidents sharing one piece of evidence would be inferred to be *the same incident* (OWL has no Unique Name Assumption). Classic modelling mistake.
6. **`handledBy` is the super-property of a chain**, so it is *non-simple*: OWL 2 DL forbids cardinality restrictions / functional on it. I only use `hasValue` on it, which is allowed.
7. **Disjointness axioms** are added on purpose: without them the reasoner can never detect a mistake (e.g. Database vs Workstation).
8. **`AllDifferent` on all named individuals**, because OWL does not assume distinct names mean distinct things.

### Open-World Assumption (OWA) — explain this in the defence
OWL does **not** assume that what is not stated is false. If `INC_006` has no severity, the reasoner does **not** conclude "it has no severity"; it only concludes "no severity is *entailed*". Consequences:
* Absence of evidence never triggers a rule: a rule only fires when the **required facts are present** (that's why our rules use `some`/`value` and never "not").
* `not (hasSeverity some SeverityLevel)` as a DL query returns **nothing** (query Q11, verified) – OWL cannot do "closed-world validation". For that you would use SHACL, SPARQL `FILTER NOT EXISTS`, or closure axioms (`hasEvidence only {...}`).
* A *missing* rule or *missing* fact causes **no inference**, not an error and not inconsistency. An **inconsistency** only appears when facts *contradict* axioms (tests T8/T8b).

---

## 2. Complete Class Hierarchy (asserted tree; `[D]` = defined/EquivalentTo)

```
Thing
├─ SecurityIncident
│   ├─ NetworkAttack [D]            ├─ BruteForceIncident [D]
│   ├─ MalwareAttack [D]            ├─ PrivilegeAbuseIncident [D]
│   ├─ AccessViolation [D]          ├─ BruteForceOnAdminAccount [D]  (added)
│   ├─ PhishingIncident [D]         ├─ CriticalIncident [D]          (added)
│   ├─ RansomwareIncident [D]       ├─ HighSeverityIncident [D]      (added)
│   │                               ├─ MediumSeverityIncident [D]    (added)
│   │                               └─ LowSeverityIncident [D]       (added)
├─ Asset
│   ├─ Server  ├─ Database  ├─ Workstation  ├─ NetworkDevice            (mutually disjoint)
│   └─ HighSensitivityAsset [D] · MediumSensitivityAsset [D] · LowSensitivityAsset [D]
├─ AssetSensitivity ─ LowSensitivity · MediumSensitivity · HighSensitivity
├─ SeverityLevel ─ Low · Medium · High · Critical
├─ AttackType                                                       (added)
├─ SecurityTeam ─ SecurityOperationsTeam · NetworkSecurityTeam · IncidentResponseTeam
├─ ResponseAction ─ BlockSuspiciousIP · DisableAccount · IsolateDevice · InvestigateIncident · ReviewPermissions
├─ SecurityEvidence
│   ├─ FailedLogin ─ RepeatedFailedLogin [D] (added)
│   ├─ SuspiciousLogin ├─ MalwareDetected ├─ UnauthorizedAccess
│   └─ FileEncryptionActivity · PhishingEmailReported · NetworkTrafficAnomaly   (added)
└─ UserAccount ─ StandardAccount [D] · AdministratorAccount [D]
```
**Inferred additions** (visible only after reasoning): `RansomwareIncident ⊑ MalwareAttack`, `BruteForceIncident ⊑ AccessViolation`, `PrivilegeAbuseIncident ⊑ AccessViolation`, `BruteForceOnAdminAccount ⊑ BruteForceIncident`, and each sensitivity/severity class membership for individuals.

---

## 3. Object Properties

| Property | Domain | Range | Characteristics | Inverse | Notes |
|---|---|---|---|---|---|
| `hasEvidence` | SecurityIncident | SecurityEvidence | none (**not** inverse-functional, see §1.5) | `isEvidenceFor` | triggers all classification |
| `affectsAsset` | SecurityIncident | Asset | none | `affectedByIncident` | used in severity + chain |
| `hasAttackType` | SecurityIncident | AttackType | not functional (ransomware is also malware) | – | inferred by class axioms |
| `hasSeverity` | SecurityIncident | SeverityLevel | not functional | – | inferred by class axioms |
| `handledBy` | SecurityIncident | SecurityTeam | **non-simple** (chain target) | `handles` | **chain:** `affectsAsset ∘ supportedBy ⊑ handledBy` |
| `requiresAction` | SecurityIncident | ResponseAction | none | – | inferred by class axioms |
| `hasSensitivity` | Asset | AssetSensitivity | **Functional** (one level per asset) | – | |
| `supportedBy` | Asset | SecurityTeam | none (several teams may support) | `supportsAsset` | feeds the chain |
| `involvesAccount` | SecurityIncident | UserAccount | none | – | |

Property chain needed? **Yes, exactly one:** `affectsAsset o supportedBy → handledBy` ("an incident is handled by whoever supports the asset it hit").

## 4. Data Properties

| Property | Domain | Range | Functional |
|---|---|---|---|
| `incidentID` | SecurityIncident | xsd:string | yes (identifier) |
| `incidentDate` | SecurityIncident | xsd:dateTime *(not xsd:date – unsupported by HermiT)* | yes |
| `sourceIPAddress` | SecurityIncident | xsd:string | no (several IPs possible) |
| `failedLoginCount` | FailedLogin | xsd:integer | yes |
| `accountPrivilege` | UserAccount | xsd:string (`"Administrator"` / `"Standard"`) | yes |
| `assetName` | Asset | xsd:string | yes |
| `assetDescription` | Asset | xsd:string | no |

---

## 5. Logical Axioms (Manchester Syntax, extracted directly from the generated file)

### 5.1 Defined classes (EquivalentTo)
```
AdministratorAccount  ≡ UserAccount and accountPrivilege value "Administrator"
StandardAccount       ≡ UserAccount and accountPrivilege value "Standard"
HighSensitivityAsset  ≡ Asset and hasSensitivity some HighSensitivity
MediumSensitivityAsset≡ Asset and hasSensitivity some MediumSensitivity
LowSensitivityAsset   ≡ Asset and hasSensitivity some LowSensitivity
RepeatedFailedLogin   ≡ FailedLogin and failedLoginCount some xsd:integer[>= 5]

MalwareAttack         ≡ SecurityIncident and hasEvidence some MalwareDetected
RansomwareIncident    ≡ SecurityIncident and hasEvidence some MalwareDetected
                                         and hasEvidence some FileEncryptionActivity
PhishingIncident      ≡ SecurityIncident and hasEvidence some PhishingEmailReported
NetworkAttack         ≡ SecurityIncident and hasEvidence some NetworkTrafficAnomaly
BruteForceIncident    ≡ SecurityIncident and hasEvidence some RepeatedFailedLogin
AccessViolation       ≡ SecurityIncident and hasEvidence some
                          (UnauthorizedAccess or RepeatedFailedLogin or SuspiciousLogin)
PrivilegeAbuseIncident≡ SecurityIncident and hasEvidence some UnauthorizedAccess
                                         and involvesAccount some AdministratorAccount
BruteForceOnAdminAccount ≡ BruteForceIncident and involvesAccount some AdministratorAccount
```
### 5.2 Severity (defined classes)
```
CriticalIncident ≡ SecurityIncident and (RansomwareIncident or PrivilegeAbuseIncident)
                   and affectsAsset some HighSensitivityAsset
HighSeverityIncident ≡ SecurityIncident and
    (((RansomwareIncident or PrivilegeAbuseIncident) and affectsAsset some MediumSensitivityAsset)
     or (BruteForceIncident and affectsAsset some HighSensitivityAsset))
MediumSeverityIncident ≡ SecurityIncident and
    (PhishingIncident
     or (BruteForceIncident and affectsAsset some MediumSensitivityAsset)
     or (NetworkAttack and affectsAsset some HighSensitivityAsset))
LowSeverityIncident ≡ SecurityIncident and
    ((NetworkAttack and affectsAsset some (LowSensitivityAsset or MediumSensitivityAsset))
     or (MalwareAttack and affectsAsset some LowSensitivityAsset)
     or (AccessViolation and affectsAsset some LowSensitivityAsset))
```
### 5.3 Consequences (SubClassOf with `value`) — these *create* new property values
```
CriticalIncident / HighSeverityIncident / MediumSeverityIncident / LowSeverityIncident
      SubClassOf hasSeverity value Sev_Critical / Sev_High / Sev_Medium / Sev_Low
MalwareAttack SubClassOf hasAttackType value AT_Malware          (same pattern for Ransomware,
      Phishing, Network, BruteForce, PrivilegeAbuse, AccessViolation)
CriticalIncident     SubClassOf handledBy value IR_Team           (escalation)
NetworkAttack        SubClassOf handledBy value NetSec_Team
MalwareAttack        SubClassOf requiresAction value Act_IsolateDevice
BruteForceIncident   SubClassOf requiresAction value Act_BlockSuspiciousIP
NetworkAttack        SubClassOf requiresAction value Act_BlockSuspiciousIP
PhishingIncident     SubClassOf requiresAction value Act_InvestigateIncident
AccessViolation      SubClassOf requiresAction value Act_InvestigateIncident
CriticalIncident     SubClassOf requiresAction value Act_InvestigateIncident
PrivilegeAbuseIncident SubClassOf requiresAction value Act_DisableAccount
PrivilegeAbuseIncident SubClassOf requiresAction value Act_ReviewPermissions
BruteForceOnAdminAccount SubClassOf requiresAction value Act_DisableAccount
```
### 5.4 Property axioms
```
SubPropertyChainOf: affectsAsset o supportedBy   SubPropertyOf  handledBy
Inverses: hasEvidence/isEvidenceFor, affectsAsset/affectedByIncident,
          handledBy/handles, supportedBy/supportsAsset
Functional: hasSensitivity; data: incidentID, incidentDate, failedLoginCount,
            accountPrivilege, assetName
```
### 5.5 Disjointness
`Server, Database, Workstation, NetworkDevice` · `LowSensitivity, MediumSensitivity, HighSensitivity` · `Low, Medium, High, Critical` · the three team classes · `StandardAccount, AdministratorAccount` · the five response-action classes · the 9 top-level branches (SecurityIncident, Asset, AssetSensitivity, SeverityLevel, AttackType, SecurityTeam, ResponseAction, SecurityEvidence, UserAccount).

The complete list is in `axioms_manchester.txt`.

---

## 6. Sample Individuals and Assertions

**Assets**
| Individual | Type | hasSensitivity | supportedBy |
|---|---|---|---|
| Asset_CustomerDB | Database | Sens_High | SOC_Team |
| Asset_AppServer | Server | Sens_Medium | SOC_Team |
| Asset_ReceptionPC | Workstation | Sens_Low | SOC_Team |
| Asset_CoreRouter | NetworkDevice | Sens_Medium | NetSec_Team |

**Accounts** (class is *inferred* from the data property): `Acct_Admin_Sara` (`accountPrivilege "Administrator"`), `Acct_Std_Omar` (`"Standard"`), `Acct_Admin_DBA` (asserted `AdministratorAccount`).
**Teams:** `SOC_Team`, `NetSec_Team`, `IR_Team`. **Actions:** `Act_BlockSuspiciousIP`, `Act_DisableAccount`, `Act_IsolateDevice`, `Act_InvestigateIncident`, `Act_ReviewPermissions`.

**Evidence (9):** `Ev_Malware_01`, `Ev_Malware_02` (MalwareDetected) · `Ev_Encrypt_01` (FileEncryptionActivity) · `Ev_FailedLogin_01` (count **12**), `Ev_FailedLogin_02` (count **3**) · `Ev_Unauth_01`, `Ev_Unauth_02` (UnauthorizedAccess) · `Ev_Phish_01` · `Ev_NetAnomaly_01`.

**Incidents** — *asserted* facts only (each is just `type SecurityIncident` + these):
| Incident | hasEvidence | affectsAsset | involvesAccount |
|---|---|---|---|
| INC_001 | Ev_Malware_01, Ev_Encrypt_01 | Asset_CustomerDB | – |
| INC_002 | Ev_FailedLogin_01 | Asset_AppServer | Acct_Admin_Sara |
| INC_003 | Ev_Unauth_01 | Asset_AppServer | Acct_Admin_DBA |
| INC_004 | Ev_Phish_01 | Asset_ReceptionPC | Acct_Std_Omar |
| INC_005 | Ev_NetAnomaly_01 | Asset_CoreRouter | – |
| INC_006 | Ev_Unauth_02 | Asset_AppServer | Acct_Std_Omar |
| INC_007 | Ev_Malware_02 | Asset_ReceptionPC | – |
| INC_008 | Ev_FailedLogin_02 | Asset_AppServer | Acct_Std_Omar |

### Everything HermiT inferred (actual output)
| Incident | Inferred classes | hasAttackType | hasSeverity | handledBy | requiresAction |
|---|---|---|---|---|---|
| INC_001 | RansomwareIncident, MalwareAttack, **CriticalIncident** | AT_Malware, AT_Ransomware | Sev_Critical | SOC_Team, IR_Team | IsolateDevice, InvestigateIncident |
| INC_002 | BruteForceIncident, BruteForceOnAdminAccount, AccessViolation, MediumSeverityIncident | AT_BruteForce, AT_AccessViolation | Sev_Medium | SOC_Team | BlockSuspiciousIP, DisableAccount, InvestigateIncident |
| INC_003 | PrivilegeAbuseIncident, AccessViolation, HighSeverityIncident | AT_PrivilegeAbuse, AT_AccessViolation | Sev_High | SOC_Team | DisableAccount, ReviewPermissions, InvestigateIncident |
| INC_004 | PhishingIncident, MediumSeverityIncident | AT_Phishing | Sev_Medium | SOC_Team | InvestigateIncident |
| INC_005 | NetworkAttack, LowSeverityIncident | AT_Network | Sev_Low | NetSec_Team | BlockSuspiciousIP |
| INC_006 | AccessViolation *(not privilege abuse)* | AT_AccessViolation | *none* | SOC_Team | InvestigateIncident |
| INC_007 | MalwareAttack, LowSeverityIncident | AT_Malware | Sev_Low | SOC_Team | IsolateDevice |
| INC_008 | *nothing* (only 3 failed logins) | – | – | SOC_Team | – |

Also inferred: the four assets get their `…SensitivityAsset` class; `Acct_Admin_Sara` ∈ AdministratorAccount and `Acct_Std_Omar` ∈ StandardAccount; `Ev_FailedLogin_01` ∈ RepeatedFailedLogin (12 ≥ 5) but `Ev_FailedLogin_02` is not (3 < 5).

---

## 7. Reasoning Scenarios

Each scenario: **(1) facts → (2) axiom → (3) expected result → (4) how to verify in Protégé.** All "expected results" below were confirmed by running HermiT (tests in §9).
Common verification: *Reasoner ▸ HermiT ▸ Start reasoner*, then **Individuals by class** tab → select the individual → in the **Description** panel, inferred items have a **yellow background**.

**R1 – Attack classification.**
(1) `INC_001 hasEvidence Ev_Malware_01 (MalwareDetected)` and `Ev_Encrypt_01 (FileEncryptionActivity)`.
(2) `RansomwareIncident ≡ SecurityIncident and hasEvidence some MalwareDetected and hasEvidence some FileEncryptionActivity`; plus `RansomwareIncident SubClassOf hasAttackType value AT_Ransomware`.
(3) INC_001 ∈ RansomwareIncident; **and** ∈ MalwareAttack (the reasoner derives `RansomwareIncident ⊑ MalwareAttack` itself); `hasAttackType AT_Malware, AT_Ransomware`.
(4) *Individuals* ▸ INC_001 ▸ Types (yellow). *Classes* ▸ RansomwareIncident ▸ switch the hierarchy pane to **Inferred** and see it under MalwareAttack. Also DL Query `RansomwareIncident` ▸ Instances.

**R2 – Severity assessment.**
(1) INC_001 is ransomware and `affectsAsset Asset_CustomerDB`; `Asset_CustomerDB hasSensitivity Sens_High`.
(2) `HighSensitivityAsset ≡ Asset and hasSensitivity some HighSensitivity` (so CustomerDB is inferred high-sensitivity) and `CriticalIncident ≡ … (RansomwareIncident or PrivilegeAbuseIncident) and affectsAsset some HighSensitivityAsset`; `CriticalIncident SubClassOf hasSeverity value Sev_Critical`.
(3) INC_001 ∈ CriticalIncident, `hasSeverity Sev_Critical`.
(4) INC_001 ▸ Types and Object property assertions. DL Query `hasSeverity value Sev_Critical`.
*This is a chain of two inferences* (asset → HighSensitivityAsset → CriticalIncident) — nice to show.

**R3 – Privilege abuse.**
(1) INC_003: `Ev_Unauth_01 (UnauthorizedAccess)`, `involvesAccount Acct_Admin_DBA` (an AdministratorAccount), affects AppServer (Medium).
(2) `PrivilegeAbuseIncident ≡ SecurityIncident and hasEvidence some UnauthorizedAccess and involvesAccount some AdministratorAccount`; High severity rule; `PrivilegeAbuseIncident SubClassOf requiresAction value Act_DisableAccount / Act_ReviewPermissions`.
(3) INC_003 ∈ PrivilegeAbuseIncident, AccessViolation, HighSeverityIncident; actions DisableAccount, ReviewPermissions, InvestigateIncident (the last one inherited from AccessViolation).
(4) INC_003 ▸ Types, Property assertions. **Contrast:** INC_006 has the same evidence but a *standard* account → only AccessViolation, no severity, no DisableAccount.
Bonus: `Acct_Admin_Sara` is only described with the string "Administrator"; the reasoner infers she is an `AdministratorAccount` (data-property-driven classification).

**R4 – Responsible team (property chain).**
(1) `INC_005 affectsAsset Asset_CoreRouter`; `Asset_CoreRouter supportedBy NetSec_Team`. (No one ever wrote `INC_005 handledBy …`.)
(2) `affectsAsset o supportedBy ⊑ handledBy`, plus `CriticalIncident SubClassOf handledBy value IR_Team`, `NetworkAttack SubClassOf handledBy value NetSec_Team`.
(3) INC_005 `handledBy NetSec_Team`. INC_001 `handledBy SOC_Team` (chain) **and** `IR_Team` (escalation, because Critical). By the inverse: `SOC_Team handles INC_001`.
(4) INC_005 ▸ Object property assertions (yellow `handledBy`). DL Query `SecurityIncident and handledBy value IR_Team`.

**R5 – Response recommendations.**
(1) INC_002: 12 failed logins on the admin account `Acct_Admin_Sara`.
(2) `RepeatedFailedLogin ≡ FailedLogin and failedLoginCount some xsd:integer[>=5]` → BruteForceIncident ⊑ requires `Act_BlockSuspiciousIP`; `BruteForceOnAdminAccount ≡ BruteForceIncident and involvesAccount some AdministratorAccount` ⊑ requires `Act_DisableAccount`; AccessViolation ⊑ requires `Act_InvestigateIncident`.
(3) actions = {BlockSuspiciousIP, DisableAccount, InvestigateIncident}; severity Medium (brute force on Medium asset).
(4) INC_002 ▸ Types + Property assertions; DL Query `requiresAction value Act_DisableAccount` → INC_002, INC_003.

**R6 – Datatype reasoning (threshold).** INC_008's evidence has `failedLoginCount 3` → *not* RepeatedFailedLogin → INC_008 is unclassified. Change 3 → 7 → INC_008 becomes BruteForceIncident (test T6d).

**R7 – Consistency checking.** Asserting `Asset_CustomerDB` also a `Workstation` (disjoint from Database), or typing a `"Standard"` account as `AdministratorAccount`, makes the ontology **inconsistent** (tests T8/T8b).

### Known limitations (be upfront about these in the defence)
* **Severity is monotonic/lower-bound.** OWL cannot compute "the maximum severity". The rules are written so each sample incident matches exactly one severity rule. If an incident matches two (e.g. phishing **and** ransomware evidence), it receives **two** `hasSeverity` values; read the highest one.
* **Coverage gaps by design.** Generic malware on a Medium/High-sensitivity asset gets *no* severity (only on Low); ransomware on a Low asset gets Low (via MalwareAttack). Extending the rule table is easy: add a disjunct to the corresponding severity class.
* `INC_008` shows `handledBy SOC_Team` even though it is unclassified: the chain only needs "affects an asset supported by SOC".
* No `HasKey` on `incidentID` (Owlready2 doesn't write it; you can add it in Protégé under *Class ▸ SecurityIncident ▸ Keys*).

---

## 8. DL Queries (Protégé ▸ Window ▸ Tabs ▸ **DL Query**)

Type the expression in the *Query (class expression)* box, tick **Instances** (and optionally "Direct"), click **Execute**. Reasoner must be started first. Use the **name only** (Protégé's DL Query uses Manchester syntax with entity short names).

Results below were obtained by wrapping each expression as an equivalent class in HermiT (equivalent entailment check); I did not use the GUI tab itself.

| # | Query | Expected instances |
|---|---|---|
| Q1 | `RansomwareIncident` | INC_001 |
| Q2 | `hasSeverity value Sev_Critical` | INC_001 |
| Q3 | `SecurityIncident and handledBy value IR_Team` | INC_001 |
| Q4 | `SecurityIncident and requiresAction value Act_DisableAccount` | INC_002, INC_003 |
| Q5 | `SecurityIncident and affectsAsset some HighSensitivityAsset` | INC_001 |
| Q6 | `AccessViolation` | INC_002, INC_003, INC_006 |
| Q7 | `hasAttackType value AT_Phishing` | INC_004 |
| Q8 | `AdministratorAccount` | Acct_Admin_DBA, Acct_Admin_Sara |
| Q9 | `SecurityTeam and handles some CriticalIncident` | IR_Team, SOC_Team |
| Q10 | `SecurityIncident and hasSeverity some (High or Critical)` | INC_001, INC_003 |
| Q11 | `SecurityIncident and not (hasSeverity some SeverityLevel)` | **(empty)** – open-world assumption |
| Q12 | `RepeatedFailedLogin` | Ev_FailedLogin_01 |

Tip: for subclass/superclass questions, enter e.g. `MalwareAttack` and look at the **Subclasses** result: it contains `RansomwareIncident` (inferred).

---

## 9. Test Cases

"Actual" = result of running **HermiT through Owlready2** (`python run_tests.py`). Re-run each manually in Protégé and tick it off.

| ID | Input facts | Expected | Actual (HermiT) | Explanation |
|---|---|---|---|---|
| **T1** | INC_001: Ev_Malware_01 + Ev_Encrypt_01 | ∈ RansomwareIncident; attack types AT_Malware, AT_Ransomware | ✅ PASS | Defined class R1 |
| **T1b** | (class level) | `RansomwareIncident ⊑ MalwareAttack` inferred | ✅ PASS | Subsumption from definitions |
| **T2** | INC_001 ransomware + CustomerDB (High) | ∈ CriticalIncident, `hasSeverity Sev_Critical` | ✅ PASS | R2 |
| **T3** | INC_003: UnauthorizedAccess + admin account + AppServer | PrivilegeAbuse, `Sev_High`, actions {Disable, Review, Investigate} | ✅ PASS | R3 |
| **T3b** | INC_006: same evidence, **standard** account | only AccessViolation; no severity; action {Investigate} | ✅ PASS | The admin condition is what matters |
| **T3c** | Acct_Admin_Sara has only `accountPrivilege "Administrator"` | inferred AdministratorAccount; Omar inferred StandardAccount | ✅ PASS | data-property-defined class |
| **T4** | INC_001: CustomerDB supportedBy SOC; Critical | handledBy {SOC_Team, IR_Team} | ✅ PASS | chain + escalation |
| **T4b** | INC_005: CoreRouter supportedBy NetSec | handledBy {NetSec_Team}; action BlockIP; Sev_Low | ✅ PASS | chain + class rule |
| **T5** | INC_002: count 12, admin account, AppServer | BruteForce + BruteForceOnAdminAccount; Sev_Medium; {BlockIP, DisableAccount, Investigate} | ✅ PASS | R5 |
| **T5b** | INC_008: count 3 | no attack type, no severity, no actions | ✅ PASS | threshold (R6) |
| **T6a** | **Remove** `Ev_Encrypt_01` from INC_001 | attack {AT_Malware} only; **no severity**; handled by SOC only; action {IsolateDevice} | ✅ PASS | Loses Ransomware ⇒ loses Critical ⇒ loses IR escalation + Investigate |
| **T6b** | **Replace** `Asset_CustomerDB hasSensitivity` High → Medium | INC_001 becomes `Sev_High` (no longer Critical) | ✅ PASS | Same incident, different severity |
| **T6c** | **Replace** INC_006 `involvesAccount` Omar → Sara | becomes PrivilegeAbuse, `Sev_High`, +DisableAccount, +ReviewPermissions | ✅ PASS | Changing one fact changes class + severity + actions |
| **T6d** | **Replace** `failedLoginCount` 3 → 7 on Ev_FailedLogin_02 | INC_008 becomes BruteForce, `Sev_Medium`, +BlockIP | ✅ PASS | Datatype restriction |
| **T7** | New incident `INC_NEW` with no facts | nothing inferred (no error) | ✅ PASS | Open-world |
| **T8** | Assert Asset_CustomerDB also a Workstation | ontology **inconsistent** | ✅ PASS | disjointness |
| **T8b** | Assert Acct_Std_Omar (privilege "Standard") as AdministratorAccount | **inconsistent** | ✅ PASS | disjointness + data value |

**18 / 18 passed** under HermiT (via Owlready2). **Not executed:** the same tests inside the Protégé GUI.

### How to change a fact in Protégé and re-run (tests T6a–T6d)
1. **Stop** the reasoner (*Reasoner ▸ Stop reasoner*) — inferred (yellow) items disappear.
2. *Individuals* tab ▸ select the individual (e.g. `INC_001`).
3. In **Property assertions** find the old fact (e.g. `hasEvidence Ev_Encrypt_01`), click the **✕ / Delete** icon next to it. *To replace*: delete the old value, then click **＋** next to *Object property assertions*, choose the property and the new value (or double-click a data value to edit `3` → `7`).
4. *Reasoner ▸ Start reasoner* (or *Synchronize reasoner*). Reselect the individual and compare. Use *File ▸ Save* only if you want to keep the change; otherwise reload the original file to reset.
5. For a clean comparison, record the "before" with a screenshot.

---

## 10. Protégé Implementation Guide

### 10.A Fastest route: open the generated file
1. Install **Java 11+** (Protégé 5.6 bundles its own runtime on Windows/macOS installers) and **Protégé 5.6.x** from <https://protege.stanford.edu> (Download ▸ Desktop version).
2. *File ▸ Open…* ▸ choose `cyberguard.owl` ▸ Open. (If Protégé asks to *"Open in a new window"* choose *Yes*.)
3. **HermiT is already bundled** in Protégé 5.x — no installation. Check: *Reasoner* menu lists `HermiT 1.4.x`. If not: *File ▸ Check for plugins…* and install the HermiT reasoner plugin.
4. **Run the reasoner:** *Reasoner ▸ HermiT ▸* then *Reasoner ▸ Start reasoner* (Ctrl+R). Wait for "Reasoner active" in the bottom status bar.
5. **Check consistency:** if the ontology is consistent, nothing pops up and *Classes* tab shows no red `Nothing` subclasses. An inconsistent ontology gives an error dialog; use *Reasoner ▸ Explain inconsistent ontology*. Also check that **owl:Nothing has no subclasses** (*Classes ▸ owl:Thing ▸ Inferred view ▸* `Nothing`).
6. **Inspect inferred class membership:**
   * *Classes* tab ▸ in the class hierarchy pane toggle **Asserted ▸ Inferred** (the drop-down at the top of the pane) ▸ see `RansomwareIncident` move under `MalwareAttack`.
   * *Individuals by class* tab ▸ select e.g. `CriticalIncident` ▸ the right-hand **Instances** pane lists `INC_001` (inferred ones are shown with a yellow background).
   * Select an individual ▸ **Description** pane: *Types* section: inferred types are yellow.
7. **Inferred property assertions** (`hasSeverity`, `handledBy`, `requiresAction`, `hasAttackType`): open *Reasoner ▸ Configure…* and tick **Object Property Assertions** (and **Data Property Assertions**) under the inferences to compute, then *Reasoner ▸ Synchronize reasoner*. They show yellow under *Object property assertions* of the individual. *(Exact option labels differ between Protégé versions.)*
8. **DL Query:** *Window ▸ Tabs ▸ DL Query* (if missing: *Window ▸ Views ▸ Query views ▸ DL query* then add the tab). Run the queries of §8.

### 10.B Building it by hand (to understand and defend every part)
All typing below uses **Manchester Syntax** in Protégé's expression editors. Work in this order (the order avoids "unknown name" errors).

**Step 0 – New ontology.** *File ▸ New…* ▸ IRI `http://cyberguard.example.org/ontology`. *Active ontology* tab ▸ confirm the IRI.

**Step 1 – Classes** (*Entities* tab ▸ *Classes* ▸ select `owl:Thing`). Use the **Add subclass** and **Add sibling class** icons above the class hierarchy pane. Create top-level classes: `SecurityIncident, Asset, AssetSensitivity, SeverityLevel, AttackType, SecurityTeam, ResponseAction, SecurityEvidence, UserAccount`. Then select each parent and add its children exactly as listed in §2. Create the **defined** classes (`CriticalIncident`, `HighSensitivityAsset`, `RepeatedFailedLogin`, …) as plain subclasses first; you turn them into defined classes in Step 5.
**Disjointness:** select the parent (e.g. `Asset`) ▸ *Edit ▸ Make primitive siblings disjoint* (applies to its *primitive* children Server/Database/Workstation/NetworkDevice). Do the same for the 9 top-level classes (select `owl:Thing`), for `SeverityLevel`, `AssetSensitivity`, `SecurityTeam`, `ResponseAction`. Do `StandardAccount`/`AdministratorAccount` after Step 5 via *Disjoint With* on the class description.

**Step 2 – Object properties** (*Object properties* tab ▸ *Add sub-property*). Names, domain, range as in §3. For each: select it, in the **Description** pane click **＋** next to *Domains (intersection)* ▸ pick the class; same for *Ranges*. For inverse: click **＋** next to *Inverse Of* ▸ pick the inverse name (create the inverse property first). Characteristics: tick **Functional** for `hasSensitivity` only.
**Property chain:** select `handledBy` ▸ in *Description*, **＋** next to **SubProperty Of (Chain)** ▸ choose `affectsAsset` then `supportedBy` ▸ OK.

**Step 3 – Data properties** (*Data properties* tab) per §4: set Domain (class), Range (datatype from the drop-down, e.g. `xsd:dateTime`, `xsd:integer`, `xsd:string`), tick **Functional** where listed. **Do not use `xsd:date`.**

**Step 4 – Reference individuals** (*Individuals by class* tab ▸ select the class ▸ *Add individual* purple diamond ◆). Create `Sens_Low` (type LowSensitivity) … `Sev_Critical` (type Critical), `AT_…` (type AttackType), the 3 teams, the 5 actions. Then *Individuals ▸ select all ▸ Different individuals* (or on one individual: *Different Individuals* ▸ add the others).

**Step 5 – Axioms.** *Classes* tab ▸ select the class ▸ **Description** pane ▸ *Equivalent To* **＋** ▸ type the expression ▸ OK. (Use Ctrl+Space for autocomplete.) Paste the expressions from §5.1 and §5.2, e.g.

| Select class | Field | Expression to type |
|---|---|---|
| `RansomwareIncident` | Equivalent To | `SecurityIncident and (hasEvidence some MalwareDetected) and (hasEvidence some FileEncryptionActivity)` |
| `RepeatedFailedLogin` | Equivalent To | `FailedLogin and (failedLoginCount some xsd:integer[>= 5])` |
| `AdministratorAccount` | Equivalent To | `UserAccount and (accountPrivilege value "Administrator")` |
| `CriticalIncident` | Equivalent To | `SecurityIncident and (RansomwareIncident or PrivilegeAbuseIncident) and (affectsAsset some HighSensitivityAsset)` |
| `CriticalIncident` | SubClass Of | `hasSeverity value Sev_Critical` (add again for `handledBy value IR_Team`, `requiresAction value Act_InvestigateIncident`) |

Add all rows of §5.3 the same way (*SubClass Of* **＋**). Parentheses around each restriction are **required** in Protégé's Manchester parser when combined with `and`/`or`.
**Gotcha:** if you add an `Equivalent To` to a class that still has a wrong asserted superclass, the reasoner may report unexpected results; keep asserted parents as in §2.

**Step 6 – Individuals and assertions.** For every incident: *Individuals ▸ ◆ Add* name it (e.g. `INC_001`), *Types*: `SecurityIncident` **only** (never the inferred class — that would defeat the purpose). **Property assertions ▸ ＋** `hasEvidence` → `Ev_Malware_01` etc. Data assertions: `incidentID "INC-001"^^xsd:string`; `incidentDate "2026-12-01T09:30:00"^^xsd:dateTime`. For `Ev_FailedLogin_01`: data assertion `failedLoginCount 12` (xsd:integer). Accounts: add only `accountPrivilege "Administrator"` and type `UserAccount` — the specific class is inferred. Fill the tables of §6.

**Step 7 – Run and verify** as in 10.A steps 4–8, comparing with the table "Everything HermiT inferred".

---

## 11. GitHub README Structure (suggested for your repo)

```
cyberguard-ai/
├── README.md                    ← project summary (use headings below)
├── ontology/
│   ├── cyberguard.owl           ← the ontology (RDF/XML)
│   └── axioms_manchester.txt    ← human-readable axioms
├── docs/
│   ├── architecture.md          ← §1–2   (class hierarchy, design decisions)
│   ├── properties.md            ← §3–4
│   ├── reasoning-scenarios.md   ← §7
│   └── screenshots/             ← your Protégé screenshots (before/after reasoner)
├── tests/
│   ├── test-cases.md            ← §9 (fill the "Actual (Protégé)" column yourself)
│   ├── run_tests.py  run_queries.py  test_results.json
└── scripts/
    └── build_ontology.py
```
Suggested README headings: **1. Overview & objectives · 2. Technologies (Protégé 5.6, HermiT, OWL 2 DL, Owlready2 for scripts) · 3. Ontology architecture · 4. Reasoning scenarios · 5. How to open and run (10.A) · 6. DL queries · 7. Tests and results · 8. Limitations & open-world discussion · 9. Team members / course info.**

### Re-running my automated checks (optional)
```bash
pip install owlready2        # bundles HermiT; needs Java 11+ on PATH
python build_ontology.py     # regenerates cyberguard.owl
python run_reasoner.py hermit
python run_tests.py          # 18 tests
python run_queries.py        # DL-query equivalents
```
