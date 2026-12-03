<!-- markdownlint-disable -->

# Hardening Report: rtCamp--action-deploy-wordpress/v3.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rtCamp--action-deploy-wordpress/v3.4.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag rather than a SHA digest: `image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.1'`. Pin it to an @sha256 digest.

Locations:

- `action.yml:6`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 95e27af..2d2b822 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,7 @@ description: 'Deploy WordPress code to a server'
 author: 'rtCamp'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.1'
+  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.1@sha256:7f470e9faecee45df54ae61de30d5afbc5d02127931d38135aa4b56036a6a344'
 branding:
   icon: 'upload-cloud'
   color: 'yellow'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.1@sha256:7f470e9faecee45df54ae61de30d5afbc5d02127931d38135aa4b56036a6a344 (digest resolved via registry lookup, matches prior harden). Kept docker:// scheme and inline tag.

