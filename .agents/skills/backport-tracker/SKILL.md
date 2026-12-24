---
name: backport-tracker
description: >-
  Track the backport chain of an OCPBUGS Jira issue. Follows the "is blocked by" issue
  links recursively from the original OCPBUGS, collects each issue's OCP target version
  and status, summarizes the whole backport chain, and posts an automated comment on the
  issues that are already Verified or Closed stating the OpenShift version where the
  patch was rolled out.
---

# backport-tracker

When a fix is backported across OpenShift versions, every version back gets its own
OCPBUGS Jira issue. Those issues are chained by **"blocks"** links: the backport
for version *N* is blocked by the backport for version *N+1*. Given the original
OCPBUGS issue, this skill walks that chain, reports the status of every backport, and
annotates the completed ones.

## Inputs

- **Original OCPBUGS issue**: a key (e.g. `OCPBUGS-12345`) or URL. Required; if the user
  provides several, run the skill once per issue.

## Procedure

1. **Fetch the original issue** with `getJiraIssue` (Atlassian MCP, markdown format).
   Record for every issue in the chain:
   - **Key** and **summary**
   - **Status** (New, Assigned, Post, Modified, ON_QA, Verified, Release Pending,
     Closed, ...)
   - **Target version** — the OCP version this backport ships in, from the Target
     version field; values look like "4.18", "4.18.0" or "4.18.z".

2. **Follow the chain recursively**. From the issue's links, find the **"blocks"**
   link pointing at another OCPBUGS issue — that is the backport for the next version
   down. Fetch it, record it, and repeat from it until an issue has no "blocks"
   link to an OCPBUGS (that is the bottom of the chain, usually the oldest OCP version).
   - Track visited keys to guard against cycles; never fetch the same issue twice.
   - If an issue has **more than one** "blocks" OCPBUGS link, prefer the one
     whose target version is the immediate next one up; if it is still ambiguous, ask
     the user which branch of the chain to follow.
   - If an issue has not "blocks" links, check for "is depended on by" links.
   - Ignore links to non-OCPBUGS issues (e.g. the upstream Jira epic or story).

3. **Search for release version or advisory** on every issue in the chain whose status is `Verified`
   or `Closed`:
   - First check `listJiraIssueComments` on the issue. Check for comments that contains a link from Konflux to an Advisory.
   - If there isn't any comment like that, search for comments that points to a concrete release version.
   - If there is an advisory, open the link and search for the exact version of the release.

4. **Summarize the chain**, ordered from the newest version to the oldest:

   ```
   Backport chain of OCPBUGS-12345: <summary>

   | OCPBUGS | OCP version | Status | Version |
   |---------|-------------|--------|-----------------|
   | OCPBUGS-12100 | 4.17 | Closed | 4.17.23 |
   | OCPBUGS-12200 | 4.18 | Verified | - |
   | OCPBUGS-12345 | 4.19 | On_QA | - |
   ```

   End the summary with:
   - How many backports are done (Verified/Closed) vs. pending.
   - The lowest version that still has an open backport, i.e. how far the fix has
     reached down the chain.
   - Any anomalies: missing target versions, broken links (a version in the chain
     without its OCPBUGS), or ambiguous chains.

## Caveats

- The chain is only as good as its links: if a backport issue was never created or
  linked for some version, the chain simply ends early — report where it ends instead
  of assuming the versions are covered.
- Do not transition any issue status; this skill only reads.
