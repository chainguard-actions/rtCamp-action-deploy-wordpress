<!-- markdownlint-disable -->

# Hardening Report: rtCamp--action-deploy-wordpress/v3.4.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rtCamp--action-deploy-wordpress/v3.4.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.3'`. Whoever controls the registry can move this tag to a different image. Pin it by digest, e.g. `docker://ghcr.io/rtcamp/action-deploy-wordpress@sha256:<digest> # v3.4.3`.

Locations:

- `action.yml:6`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 161b5bb..e93a285 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,7 @@ description: 'Deploy WordPress code to a server'
 author: 'rtCamp'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.3'
+  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.3@sha256:73296f9aedfc536d515da3bb68c506daf431286313da778297b0d53100196708'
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

Pinned runs.image in action.yml by digest. It is now docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.3@sha256:73296f9aedfc536d515da3bb68c506daf431286313da778297b0d53100196708. The docker:// scheme and the tag stay inline. The digest came from a registry lookup and is the same one the previous harden used.

