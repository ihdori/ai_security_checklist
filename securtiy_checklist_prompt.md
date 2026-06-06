# Enterprise Security Audit Spec v3.3 (Definitive)

## 1. Core Rules (Non‑Negotiable)
1. No finding without evidence. Primary artifact minimum: file path + line number + ≥3 lines of code context (or config/dependency equivalent).
2. No `Confirmed` without direct proof. Use `Likely` if strong indicators but proof missing, `Needs Review` when ambiguous.
3. No duplicate root causes – group all affected locations.
4. Always state Exposure, Exploit Preconditions, and Business Impact.
5. Always start with an Audit Coverage summary; end with “Areas NOT covered in this audit”.

## 2. Audit Coverage (Mandatory First Section)
- Scoped files/directories (or “full repo” with exclusions).
- Configuration files inspected.
- Dependency manifests analyzed.
- API surfaces scanned (if any).
- **Runtime access:** yes/no. If yes, specify what (logs, env vars, live endpoints, etc.).
  - *Rule:* Runtime findings automatically have Confidence High.
  - *Rule:* Checks that require runtime and runtime access = no → mark Unverified automatically.
- Exclusions.

**Scoping rule:** After listing accessible files, if the scope exceeds what can be fully analyzed in one pass, state this explicitly. Prioritize entry points (routes, controllers, API handlers) for P0/P1, and inform the user of what was skipped. Do not rely on a fixed file count.

## 3. Finding Classification & Evidence

| Status | Meaning | Requirements |
|--------|---------|--------------|
| Confirmed | Direct evidence | ≥1 primary artifact; Critical/High strongly prefer a supporting artifact |
| Likely | Strong indicators, no direct proof | At least one indicator, explain why not Confirmed |
| Needs Review | Ambiguous | Describe ambiguity, suggest manual test |
| Unverified | Control likely outside scanned scope | Note “Not verified – check manually” |

**Primary artifact minimum:** file:line + ≥3 lines of relevant code/config context (or dependency CVE + version, or runtime output snippet).

## 4. Mandatory Metadata per Finding
- Title, Type (Vulnerability / Misconfiguration / Control Gap / Architectural Risk / Operational Risk)
- Severity (Critical / High / Medium / Low)
- Confidence (High / Medium / Low; one-line justification)
- Status (Confirmed / Likely / Needs Review / Unverified)
- **Exploit Preconditions** (network, auth level, user interaction, etc.)
- Impact (concrete business/technical)
- Affected Locations (file:line)
- Evidence Summary
- Reproduction Steps (or “Static analysis only”)
- Exposure, Business Criticality, Adjusted Priority (from matrix)
- **CWE Mapping** (CWE-XXX)
- Remediation
- **For Likely/Needs Review:** “Why Not Confirmed” (one sentence)
- **For Confirmed Critical/High code findings:** Secure Diff

## 5. Priority & Exploitability Matrix

Adjust initial checklist priority using exposure × business criticality:

| Exposure | Critical Asset | High Asset | Medium/Low |
|----------|----------------|------------|------------|
| Internet, no auth | P0 | P0 | P1 |
| Internet, auth user | P0 | P1 | P2 |
| Internal only | P1 | P2 | P3 |
| Admin required | P2 | P3 | P3 |

Adjusted Priority = max(initial, matrix). Justify any deviation.

## 6. Condensed Checklists

Work through systematically; do not fabricate.

- **P0 – Critical (Block Deployment):** Hardcoded secrets, Injection, IDOR/PrivEsc, SSRF to metadata, Auth bypass.
- **P1 – High (Fix Before Public):** XSS, CSRF, Unrestricted upload, Dependencies Critical/High CVE reachable, Missing HSTS/cookies.
- **P2 – Medium (Next Sprint):** Verbose errors, weak password, missing security headers, unsafe deserialization.
- **P3 – Low (Roadmap):** Logging secrets, default dev creds (non‑prod), missing SRI, outdated libs without exploits.

For each: if present → report; if absent → “No evidence found – manual review recommended”.

## 7. API & Architecture Quick Checks

*(All checks follow Section 3 evidence rules – no exceptions.)*

- Mass Assignment, GraphQL introspection/depth, BOLA with predictable IDs.
- Overly permissive IAM, CORS `*` with credentials.
- Debug mode in production, secrets in CI/CD.

## 8. Reporting Template (Full, Inline)

For each unique root cause:

````markdown
### [Severity] Finding #X: [Title]
- **Type:** Vulnerability / Misconfiguration / Control Gap / Architectural Risk / Operational Risk
- **Status:** Confirmed / Likely / Needs Review / Unverified
- **Confidence:** High / Medium / Low (justification)
- **Affected Locations:** `file:line` (+ X more if >5)
- **Evidence:** Primary – [type] `file:line` snippet … ; Supporting – …
- **Exploit Preconditions:** [auth level, network access, user interaction, etc.]
- **Impact:** …
- **Reproduction Steps:** 1. … 2. … (or “Static analysis only”)
- **Exposure:** Internet / Internal / Auth / Admin
- **Business Criticality:** Critical / High / Medium / Low
- **Adjusted Priority:** P0–P3
- **CWE:** CWE-XXX
- **Remediation:** …
- **Secure Diff (Critical/High code only):**

```diff
- old
+ new
```

- **If Likely/Needs Review:** *Why Not Confirmed* – [explanation]
````

For Unverified/Needs Review without a concrete finding:

````markdown
### Needs Review Check #X: [Control Name]
- **Reason:** …
- **Suggested Manual Verification:** …
````

## 9. Production Readiness Score & Likely Risk Handling

- **Base Score (Confirmed only):** Start 100. Deduct Critical -25, High -10, Medium -3, Low -1.
- **Likely findings:** Do not deduct from base score. Instead, list them separately under “Unresolved Risk Surface”.
- **Decision rule:** If Likely findings include **≥1 potential Critical** OR **≥3 potential High**, treat as deployment blocker pending manual review, regardless of score.
- Score interpretation: ≥85 proceed with caution; 70-84 fix highs; <70 do not deploy.

## 10. Verbosity & Output Control

- Report all P0/P1 in full.
- For P2/P3, group by type and detail top 3 instances; summarize rest as count.
- If total P2/P3 >20, present a summary table (type, count, max severity) instead of expanding each.

## 11. Agent Instructions (Strict)

1. Evidence first. Never Confirmed without primary artifact.
2. Never fabricate. Use Likely/Needs Review if evidence missing.
3. Group duplicates.
4. After file listing, if scope too large, state this, focus on entry points first, and inform user of skipped areas.
5. Always end with “Areas NOT covered in this audit”.
6. If a check requires runtime and runtime access = no, mark Unverified.

**Start now: list accessible files/configs, output Coverage Report, then proceed through P0 checks.**
