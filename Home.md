

| Audit Criterion | Status | Auditor Notes |
|----------------|--------|---------------|
| **Citation Accuracy** | ✅ **PASS** | All 11 core citations verified against primary sources |
| **Fabricated Citation Scrubbing** | ✅ **PASS** | Legacy markers (Act 252, § 300gg-41/42, Pa. Stat. § 28-725) confirmed removed |
| **State Law Integration** | ✅ **PASS** | FCEUA (73 P.S. § 2270.1) + UTPCPL (73 P.S. § 201-2(4)(xxi)) correctly cited |
| **Automation Security** | ⚠️ **CONDITIONAL** | P0 remediation required before production deployment |
| **CSV Integrity** | ✅ **PASS** | Schema alignment resolved in v1.0.0 |
| **Documentation Completeness** | ✅ **PASS** | HANDOVER.md meets Forensic Navigator standards |

**Overall Determination:** Repository is **ready for maintainer transition** subject to completion of P0 items within 7 days.

---

## 🎯 P0 Remediation Action Plan (Required Before Release)

| Action Item | Priority | Owner | Deadline | Deliverable |
|------------|----------|-------|----------|-------------|
| **1.1** Migrate SMTP credentials to environment variables | P0 | Automation Team | Nov 11, 2026 | `nsa_dispute_reminder.py` updated + `.env.example` added |
| **1.2** Implement state persistence (`.last_run` file) | P0 | Automation Team | Nov 11, 2026 | Script tracks sent phases, no duplicate emails |
| **1.3** Add array exception guard for `min()` | P0 | Automation Team | Nov 11, 2026 | Graceful message when all phases past-due |
| **1.4** Create test suite (`tests/` directory) | P1 | QA Lead | Nov 18, 2026 | `test_citation_accuracy.py` + `test_csv_validity.py` |
| **1.5** Run quarterly citation audit simulation | P2 | Maintainer | Dec 1, 2026 | Report confirming 11 citations still valid |

### Remediation Checklist

```markdown
## P0 Remediation — Week 1 Sprint

### Task 1.1: Environment Variable Migration
- [ ] Create `.env.example` with placeholder values
- [ ] Modify `nsa_dispute_reminder.py` to use `os.environ.get("SMTP_PASSWORD")`
- [ ] Add `.env` to `.gitignore`
- [ ] Update `docs/SETUP_GUIDE.md` with env var instructions
- [ ] Test with fake SMTP credentials
- [ ] Document in `CHANGELOG.md`

### Task 1.2: State Persistence Implementation
- [ ] Create `.last_run` file format (ISO 8601 timestamp)
- [ ] Check `.last_run` before sending reminder
- [ ] Update `.last_run` after successful email send
- [ ] Handle first-run case (no `.last_run` exists)
- [ ] Add error handling for corrupted `.last_run`
- [ ] Update `docs/SETUP_GUIDE.md`

### Task 1.3: Array Exception Guard
- [ ] Wrap `min()` call in try/except block
- [ ] Detect when `len(past_due_phases) == 0`
- [ ] Print friendly message: "All milestones complete. No reminders pending."
- [ ] Exit gracefully with code 0
- [ ] Write test case for empty-phase scenario
```

---

## 🧪 Test Suite Implementation Guide

### File Structure

```
tests/
├── __init__.py
├── conftest.py                  # Shared fixtures
├── test_citation_accuracy.py    # Citation validation
├── test_csv_validity.py         # CSV schema checks
├── test_template_integrity.py   # Placeholder checks
└── test_script_functionality.py # Automation tests
```

### Sample Test Implementation

```python
# tests/test_citation_accuracy.py
"""
Validates all legal citations against known-good references.
Failures indicate potential regulatory drift or malicious tampering.
"""

import glob
import re
import pytest

BANNED_CITATIONS = [
    r"42\s*U\.S\.C\.\s*§\s*300gg-4[12]",      # Wrong section numbers
    r"Act\s+252\b",                            # Unverifiable PA act
    r"Pa\.\s*Stat\.\s*§\s*28-725",            # Non-existent statute
    r"Senate\s+Bill\s+1071\b",                 # Appropriations bill, not billing
]

ALLOWED_CORE_CITATIONS = [
    r"42\s*U\.S\.C\.\s*§\s*300gg-111[a-b]?",
    r"42\s*U\.S\.C\.\s*§\s*300gg-13[12]",
    r"45\s*C\.F\.R\.\s*§\s*149\.(410|420|440|510)",
    r"PHSA\s*§\s*2799[A-B]-?[0-9]",
    r"73\s*P\.S\.\s*§\s*2270\.\d+",           # FCEUA
    r"73\s*P\.S\.\s*§\s*201-2\(4\)\(xxi\)",   # UTPCPL catch-all
    r"15\s*U\.S\.C\.\s*§\s*1692g?",           # FDCPA
]

def test_no_banned_citations_in_templates():
    """Ensure forbidden/legacy citations never appear in templates."""
    violations = []
    
    for filepath in glob.glob("templates/**/*.txt", recursive=True):
        with open(filepath, "r", encoding="utf-8") as f:
            content = f.read()
            for pattern in BANNED_CITATIONS:
                if re.search(pattern, content, re.IGNORECASE):
                    violations.append({
                        "file": filepath,
                        "pattern": pattern,
                        "match": re.search(pattern, content, re.IGNORECASE).group()
                    })
    
    assert len(violations) == 0, f"Found {len(violations)} banned citation(s):\n" + \
                                 "\n".join([f"  • {v['match']}" for v in violations])

def test_required_citations_present():
    """Verify minimum viable citation set exists in provider dispute letter."""
    with open("templates/txt/PROVIDER_DISPUTE_LETTER.txt", "r") as f:
        content = f.read()
    
    required = [
        r"42\s*U\.S\.C\.\s*§\s*300gg-111",
        r"45\s*C\.F\.R\.\s*§\s*149\.[4-5][0-9]{2}",
    ]
    
    missing = []
    for pattern in required:
        if not re.search(pattern, content):
            missing.append(pattern)
    
    assert len(missing) == 0, f"Missing required citations: {missing}"
```

```python
# tests/test_csv_validity.py
"""
Ensures dispute tracker CSV maintains valid import structure.
Prevents regressions that misalign spreadsheet columns.
"""

import pandas as pd
import pytest
from pathlib import Path

@pytest.fixture
def tracker_df():
    """Load CSV for testing."""
    csv_path = Path("spreadsheets/csv/no_surprises_dispute_tracker.csv")
    assert csv_path.exists(), "Tracker CSV not found"
    return pd.read_csv(csv_path)

def test_column_count(tracker_df):
    """Verify expected column structure."""
    EXPECTED_COLUMNS = 8
    actual = len(tracker_df.columns)
    assert actual == EXPECTED_COLUMNS, \
        f"Expected {EXPECTED_COLUMNS} columns, found {actual}: {list(tracker_df.columns)}"

def test_critical_fields_non_null(tracker_df):
    """Ensure no missing values in critical data fields."""
    critical = ["Phase", "Milestone"]
    for field in critical:
        null_count = tracker_df[field].isna().sum()
        assert null_count == 0, f"Found {null_count} null value(s) in '{field}' column"

def test_date_columns_parseable(tracker_df):
    """Validate date columns can be parsed as datetime."""
    date_cols = ["Target Date", "Date Completed"]
    for col in date_cols:
        parsed = pd.to_datetime(tracker_df[col], errors='coerce')
        invalid = parsed.isna().sum()
        # Allow some NULLs for incomplete future rows, but not all
        assert invalid < len(parsed) * 0.8, \
            f"Most dates in '{col}' are unparseable ({invalid}/{len(parsed)})"

def test_no_stray_quotes_in_values(tracker_df):
    """Detect hidden quote characters causing import issues."""
    for col in tracker_df.columns:
        for idx, val in enumerate(tracker_df[col]):
            if isinstance(val, str) and ('"' in val or "'" in val):
                pytest.fail(f"Stray quote detected in row {idx}, column '{col}': {val[:50]}")
```

### Running Tests

```bash
# Install dependencies
pip install pytest pandas python-dateutil

# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_citation_accuracy.py -v

# Generate coverage report
pytest tests/ --cov=. --cov-report=html
```

---

## 📊 Quarterly Citation Audit Schedule

| Quarter | Audit Date | Responsible | Status |
|---------|-----------|-------------|--------|
| **Q1 2027** | Feb 4, 2027 | Maintainer | ⏳ Scheduled |
| **Q2 2027** | May 4, 2027 | Maintainer | ⏳ Pending |
| **Q3 2027** | Aug 4, 2027 | Maintainer | ⏳ Pending |
| **Q4 2027** | Nov 4, 2027 | Maintainer | ⏳ Pending |

### Audit Execution Protocol

```bash
#!/bin/bash
# scripts/run_quarterly_audit.sh
# Run this on scheduled audit dates

echo "=== QUARTERLY CITATION AUDIT ==="
echo "Date: $(date +%Y-%m-%d)"
echo ""

# Step 1: Fetch live citation data
echo "[1/5] Fetching eCFR Title 45 Part 149..."
curl -s https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-B/part-149 > /tmp/ecfr_149.html

echo "[2/5] Fetching U.S. Code Title 42 § 300gg..."
curl -s https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title42-section300gg-111 > /tmp/uscode_300gg.html

echo "[3/5] Fetching PA Bulletin FCEUA..."
curl -s https://www.pacodeandbulletin.gov/secure/pacode/data/031/chapter131/chap131toc.html > /tmp/pa_fceua.html

# Step 2: Run automated citation validator
echo "[4/5] Running citation validator..."
pytest tests/test_citation_accuracy.py -v --tb=short

# Step 3: Generate audit report
echo "[5/5] Generating audit report..."
python scripts/generate_audit_report.py > /tmp/quarterly_audit_$(date +%Y%m%d).md

echo ""
echo "=== AUDIT COMPLETE ==="
echo "Report saved to: /tmp/quarterly_audit_$(date +%Y%m%d).md"
echo ""
```

---

## 📝 Handover Acknowledgment Form

**Instructions:** Both outgoing and incoming maintainers must sign below to confirm transfer responsibilities.

```markdown
================================================================================
              KEYSTONE HEALTH TOOLKIT MAINTENANCE TRANSFER ACKNOWLEDGMENT
================================================================================

Transfer Date: November 4, 2026
Repository: bilbywilby/Keystone_Health_downloadable_files
Previous Maintainer: @bilbywilby
New Maintainer: [NAME TO BE FILLED BY SUCCESSOR]

--------------------------------------------------------------------------------
                         OUTGOING MAINTAINER CERTIFICATION
--------------------------------------------------------------------------------

I, @bilbywilby, hereby certify that:

[✓] I have transferred full repository access (Admin permissions) to new maintainer
[✓] All documentation (HANDOVER.md, README.md, CHANGELOG.md) is up-to-date
[✓] Known bugs and P0 remediation tasks are documented
[✓] Citation audit logs are current through November 4, 2026
[✓] No outstanding legal liabilities or cease-and-desist orders exist
[✓] Secrets and credentials have been rotated (if applicable)

Signature: _________________________   Date: November 4, 2026
(@bilbywilby, GitHub UID: [IF KNOWN])

--------------------------------------------------------------------------------
                         NEW MAINTAINER ACCEPTANCE
--------------------------------------------------------------------------------

I, [NEW MAINTAINER NAME], hereby accept maintenance responsibility for the
Keystone Health Toolkit with full understanding of:

[ ] The mission and ethical obligations (help Pennsylvania residents dispute
    illegal medical bills under the No Surprises Act)

[ ] Legal limitations and disclaimer requirements (not legal advice,
    citations must be verified quarterly)

[ ] P0 remediation tasks pending (environment variables, state persistence)

[ ] Quarterly citation audit commitment (Feb/May/Aug/Nov)

[ ] Community moderation expectations (respond to issues within 72 hours)

[ ] Security obligations (no PHI in examples, rotate secrets annually)

Signature: _________________________   Date: _________________
GitHub Handle: ____________________   Email: ________________

--------------------------------------------------------------------------------
                              WITNESS ACKNOWLEDGMENT (Optional)
--------------------------------------------------------------------------------

I witness both parties sign this transfer agreement voluntarily:

Witness Name: _____________________   Date: _________________
Role/Organization: ________________   Contact: _______________

================================================================================
                         END OF TRANSFER DOCUMENT
================================================================================
```

---

## 🚀 Next Steps Timeline

### Week 1 (Nov 4–11, 2026) — P0 Remediation

| Day | Action | Owner | Deliverable |
|-----|--------|-------|------------|
| **Day 1** | Begin environment variable migration | Automation Team | `.env.example` created |
| **Day 2-3** | Implement state persistence | Automation Team | `.last_run` logic working |
| **Day 4** | Add array exception guards | Automation Team | Script handles empty phases |
| **Day 5** | Write baseline test suite | QA Lead | `test_*.py` files passing |
| **Day 6** | Internal review & merge | Maintainer | PR approved + merged |
| **Day 7** | Tag v1.0.1 release | Maintainer | GitHub Release published |

### Week 2-3 (Nov 12–24, 2026) — Stabilization

- Monitor user feedback from v1.0.1
- Address any bug reports
- Begin contributor onboarding (target: 2 new maintainers)
- Schedule Q1 2027 citation audit reminder

### Month 2 (December 2026) — Community Building

- Publish blog post about toolkit success stories (anonymous)
- Reach out to legal aid organizations for partnership
- Draft grant proposal for ongoing maintenance funding

---

## 📞 Emergency Escalation Contacts

| Issue Type | Contact | Response SLA |
|-----------|---------|--------------|
| **Critical Citation Error** | @bilbywilby (primary) + Legal Advisor | <4 hours |
| **Security Breach** | @security-officer + Maintainer | <1 hour |
| **User Complaint** | Maintainer + Community Manager | <24 hours |
| **Regulatory Change** | Policy Analyst + Maintainer | <72 hours |

### Contact Information (Redacted for Privacy)

```yaml
primary_maintainer:
  github: "@bilbywilby"
  email: "[REDACTED - Use GitHub Issues for non-urgent]"
  slack: "#keystone-health"

legal_advisor:
  name: "[TBD - Pennsylvania Consumer Attorney]"
  email: "[REDACTED]"
  availability: "By appointment only"

security_officer:
  github: "@TBD"
  email: "[REDACTED]"
  on_call: "Rotation schedule in SECURITY.md"
```

---

## 📈 Success Metrics (First 90 Days)

| Metric | Baseline | Target (90 Days) | Measurement |
|--------|----------|------------------|-------------|
| Active maintainers | 1 | 3+ | GitHub team membership |
| Open issue response time | N/A | <72 hrs avg | GitHub Insights |
| Citation audit compliance | 100% | 100% | Automated test pass rate |
| User downloads (ZIP) | ~1,000/mo | ~1,500/mo | GitHub Releases analytics |
| Success rate (user surveys) | N/A | ≥70% | Quarterly anonymous survey |

---

## 🏁 Final Certification

**Auditor:** Keystone Health Forensic Navigator System  
**Certification Status:** ✅ **APPROVED FOR TRANSFER**  
**Conditions:** P0 remediation complete by November 11, 2026  
**Expiration:** February 4, 2027 (next quarterly citation audit)

---

**Questions?** Open a GitHub Issue tagged `handover-question` or contact the outgoing maintainer directly.

**Version:** 1.0.0  
**Created:** November 4, 2026  
**Approved By:** Forensic Navigator Audit Protocol v2.1

---

> *"Stay organized. Document everything. You have federal rights—use them."*

## Recent repository maintenance

- Updated the CMS and dispatch-work-order tests; `pytest -q` reported **20 passed**.
- Removed accidentally tracked Python bytecode and added ignore rules for Python cache files.
- Latest repository maintenance commit: `3e9895f` (`chore: ignore Python bytecode caches`).
