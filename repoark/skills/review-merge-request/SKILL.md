---
name: review-merge-request
description: Review a merge request on the Repoark server. Use when the person asks to review, check or comment on a merge request (for example "review !14 in platform/billing"), or asks if a merge request is ready to merge.
---

# Review a merge request in Repoark

1. Call `get_merge_request` with the repository (`project/name`) and the number. Without a number, it lists the open merge requests.
2. Read the changed files with `read_file`. Read the tests that the change touches.
3. Look for real problems: wrong results, missing checks, security holes, missing tests. Ignore style that a formatter fixes.
4. Write the review as one comment with `comment`. Name each problem with its file and line, and say how to fix it. Give `reason` and `sources`.
5. Merge only when the person asks. `merge` does not merge at once: Repoark asks a Maintainer or Owner to approve it with a security key. Tell the person that the request waits in Repoark (AI tools).
