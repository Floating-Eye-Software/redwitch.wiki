# **PLAN – QMS Repository Architecture and Go-Live Transition**

**Slug:** Repo-Migration-Plan  
**Revision:** r1  
**Effective Date:** [YYYY-MM-DD]  
**Related SOP:** Quality-Planning-SOP, Change-Control-SOP  
**Controlled Source:** https://github.com/mlehotay/redwitch/wiki/Repo-Migration-Plan  

---

## **1. Introduction**

* **Purpose:**
Define and control the transition from the Red Witch wiki-based QMS prototype to a dedicated, controlled GitHub repository (`fley-qms`) that supports branch protection, Pull Request approvals, and formal document change control.

* **Scope:**
  Organization-wide. Applies to all QMS-controlled documentation, including the Quality Manual, SOPs, Work Instructions, Templates, and Records migrated from `redwitch.wiki`.

* **Applicable Standards & Regulations:**

  * ISO 9001:2015 § 6.3 – Planning of Change
  * ISO 13485:2016 § 4.2 – Document Control
  * 21 CFR 820.40 – Document Controls

---

## **2. Quality Objectives**

* Establish a **controlled repository** (`fley-qms`) with protected `main` branch and enforced review rules.
* Preserve the **complete commit history** from the Red Witch wiki.
* Achieve **baseline sign-off** (`QMS_Baseline_r1`) by Top Management.
* Ensure **change control readiness**: no direct commits to `main`; all future edits via PR workflow.
* Separate **product website** (`redwitch`) from **QMS governance system** (`fley-qms`).

---

## **3. Quality Processes**

* **Design & Development Controls:**
  Plan and execute migration activities as controlled design changes under the *Change-Control-SOP*.
* **Configuration Management:**
  Establish protected `main` branch and enforce CODEOWNERS approvals.
* **Verification of Effectiveness:**
  Verify that Pull Request workflow, branch protection, and publication synchronization operate as intended.
* **Risk & Opportunity Management:**
  Address the limitation identified during pilot (“GitHub wikis cannot support Pull Requests”) by implementing a compliant architecture.

---

## **4. Metrics & Measurement**

| Metric                         | Target            | Measurement Method          |
| ------------------------------ | ----------------- | --------------------------- |
| Controlled repository created  | 1 (`fley-qms`)    | GitHub UI verification      |
| Branch protection enabled      | 100% (`main`)     | Review repository settings  |
| Successful migration PR merged | ≥ 1 baseline PR   | Pull Request logs           |
| Baseline tag created           | `QMS_Baseline_r1` | `git tag -l` output         |
| Verification record approved   | 1 completed issue | Go-Live Verification Record |

---

## **5. Quality Assurance Activities**

* Internal review of the `qms-setup` branch before migration PR.
* Pull Request approval by Quality Manager and Top Management.
* Post-merge verification of protection rules and `CODEOWNERS`.
* Tag creation and validation of repository integrity.
* Independent verification of migration effectiveness using checklist in Appendix A.

---

## **6. Roles & Responsibilities**

| Role                              | Responsibilities                                            | Authority                               |
| --------------------------------- | ----------------------------------------------------------- | --------------------------------------- |
| **Quality Manager**               | Approves plan, reviews configuration, and verifies baseline | Approve Go-Live PR and baseline tag     |
| **Project Owner / Administrator** | Executes migration, applies branch protection, manages tags | Manage repo settings and configurations |
| **Top Management**                | Approves baseline go-live                                   | Authorize QMS activation                |
| **Contributors**                  | Follow controlled change workflow post-go-live              | Submit PRs under Change-Control-SOP     |

---

## **7. Records & Documentation**

| Record                           | Location             | Retention |
| -------------------------------- | -------------------- | --------- |
| Controlled QMS repository        | `fley-qms`           | Permanent |
| Migration / Go-Live PR           | GitHub Pull Requests | Permanent |
| Branch protection configuration  | GitHub settings      | Permanent |
| Tag `QMS_Baseline_r1`            | Git repository       | Permanent |
| Go-Live Verification Record      | GitHub Issues        | Permanent |
| Archived `redwitch.wiki` content | Git repository       | Permanent |

---

## **8. Linkage to Execution**

* **Milestones:**
  * [QMS Foundations](https://github.com/mlehotay/redwitch/milestone/1)

* **Project Board:**
  * [FLEY QMS Kanban](https://github.com/users/mlehotay/projects/3)

* **Issues:**

  * [#28 Create Controlled QMS Repository](https://github.com/mlehotay/redwitch/issues/28)
  * [#7 - SOP: Pull Request Procedure (Change Control)](https://github.com/mlehotay/redwitch/issues/7)

* **Linked Work Instructions:**

  * [WI – GitHub-Change-Control](https://github.com/mlehotay/redwitch/wiki/GitHub-Change-Control)
  * [WI – GitHub-QMS-Setup](https://github.com/mlehotay/redwitch/wiki/GitHub-QMS-Setup)

* **Appendix:**

  * [Appendix A – Repository Migration Execution](https://github.com/mlehotay/redwitch/wiki/Repo-Migration-Plan#appendix-a---repository-migration-execution) – Defines the controlled step-by-step execution process referenced by this plan.

---

## **9. Continuous Improvement**

* The migration serves as the **first continuous improvement cycle** validating QMS configuration management.
* Capture lessons learned and review during the next Management Review.
* Update *Document-Control-SOP*  to reference `fley-qms` as the controlled document source.
* Conduct annual verification of branch protection, tagging, and access control effectiveness.

---

# **Appendix A – Repository Transition Execution (Final Controlled Version)**

**Linked Plan:** Repo-Migration-Plan  
**Purpose:** Define the controlled, auditable process for migrating the Red Witch QMS wiki to `fley-qms` while preserving full commit history and establishing a controlled, protected baseline branch (`main`) governed by `@mlehotay`.  

---

## **A1. Pre-Execution Checklist**

1. Migration plan approved by Quality Manager and Top Management.
2. Confirm access to both repositories:

   * Source: `redwitch.wiki`
   * Target: `fley-qms`
3. Verify local Git access and GitHub credentials for `mlehotay`.
4. Ensure all Red Witch wiki content is finalized before migration.
5. Communicate go-live readiness to all approvers.

---

## **A2. Migration Preparation (Preserve Full History)**

### **Step 1: Clone the Red Witch wiki repository**

```bash
git clone https://github.com/mlehotay/redwitch.wiki.git
cd redwitch.wiki
```

---

### **Step 2: Rename the wiki branch**

Rename the default `master` branch to `qms-setup` (the staging branch for migration).

```bash
git branch -m master qms-setup
```

---

### **Step 3: Add target repository as remote**

```bash
git remote add fley git@github.com:mlehotay/fley-qms.git
```

---

### **Step 4: Push history-preserved branch**

```bash
git push -u fley qms-setup
```

✅ This pushes all files and history from the wiki into the new repository as `qms-setup`.

---

## **A3. Initialize Controlled `main` Branch**

1. Create a new orphan branch named `main`:

   ```bash
   git checkout --orphan main
   git reset --hard
   ```

2. Create the `.github/CODEOWNERS` file (this will be the **only** file on `main`):

   ```bash
   mkdir -p .github
   echo "/* @mlehotay" > .github/CODEOWNERS
   git add .github/CODEOWNERS
   git commit -m "Initialize controlled main branch with CODEOWNERS"
   git push origin main
   ```

✅ `main` now exists with one commit defining repository control — no content files.

---

## **A4. Configure Repository Settings in GitHub Web UI**

### **Step 1: Set Default Branch**

1. Navigate to the `fley-qms` repository on GitHub.
2. Go to **Settings → Branches**.
3. Under *Default branch*, select **main**.
4. Click **Update**.

---

### **Step 2: Configure Branch Protection for `main`**

In **Settings → Branches → Add rule**, configure:

| Setting                                         | Value           |
| ----------------------------------------------- | --------------- |
| **Branch name pattern**                         | `main`          |
| **Require pull request reviews before merging** | ✅               |
| **Required approving reviewers**                | 1               |
| **Require review from CODEOWNERS**              | ✅               |
| **Include administrators**                      | ✅               |
| **Restrict who can push**                       | `mlehotay` only |
| **Disallow force pushes**                       | ✅               |
| **Disallow deletions**                          | ✅               |

Save the rule.

---

## **A5. Create the Go-Live Pull Request**

1. Open the **Pull Requests** tab in `fley-qms`.
2. Click **New Pull Request**.

   * **Base:** `main`
   * **Compare:** `qms-setup`
3. Title:

   ```
   FLEY QMS Go-Live – Initial Controlled Baseline
   ```
4. Description:
   Reference this plan and describe that it migrates all historical QMS content from `redwitch.wiki` under change control.
5. Submit the PR for review.
6. Approve and merge the PR as `@mlehotay` using **Merge Commit** (not squash or rebase).

---

## **A6. Tag the Baseline**

After merging the PR:

```bash
git fetch origin
git checkout main
git tag QMS_Baseline_r1
git push origin QMS_Baseline_r1
```

✅ This tag represents the first approved controlled baseline for `fley-qms`.

---

## **A7. Post-Merge Configuration**

* Verify branch protection is enforced.
* Lock or archive `qms-setup` to make it read-only.
* Create a **Go-Live Verification Record** issue including:

  * PR number
  * Tag name (`QMS_Baseline_r1`)
  * Date and approver (`mlehotay`)
  * Verification checklist results

---

## **A8. Verification Checklist**

| Verification Item             | Evidence Source     |
| ----------------------------- | ------------------- |
| Controlled repo created       | GitHub UI           |
| Branch protection active      | Settings screenshot |
| Migration PR merged           | PR log              |
| Tag `QMS_Baseline_r1` created | `git tag -l` output |
| Verification record approved  | GitHub Issue        |

---

## **A9. Post-Go-Live Branch Model**

| Branch      | Purpose                             |
| ----------- | ----------------------------------- |
| `main`      | Controlled QMS baseline (protected) |
| `qms-setup` | Historical wiki import (read-only)  |
| `change/*`  | Change requests under control       |
| `feature/*` | New documents or processes          |
| `fix/*`     | Minor corrections                   |

All updates to `main` must occur via **approved Pull Requests**.

---

## **A10. Records and Retention**

| Record                           | Location             | Retention |
| -------------------------------- | -------------------- | --------- |
| Go-Live PR and approvals         | GitHub Pull Requests | Permanent |
| Tag `QMS_Baseline_r1`            | Git tags             | Permanent |
| Branch protection configuration  | GitHub settings      | Permanent |
| Verification Record              | GitHub Issues        | Permanent |
| Archived `redwitch.wiki` content | `qms-setup` branch   | Permanent |

---

### ✅ **Outcome**

* `fley-qms` repository created with **full commit history preserved**.
* Controlled `main` branch initialized with `.github/CODEOWNERS` only.
* Branch protection and approval rules enforced via GitHub UI.
* Only `@mlehotay` authorized for Pull Request approval and branch changes.
* Baseline tag `QMS_Baseline_r1` established.
* QMS now operates under formal change control in compliance with ISO and FDA document control requirements.
