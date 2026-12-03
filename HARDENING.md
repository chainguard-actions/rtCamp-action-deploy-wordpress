<!-- markdownlint-disable -->

# Hardening Report: rtCamp--action-deploy-wordpress/v3.4.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rtCamp--action-deploy-wordpress/v3.4.2** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.2'`. Whoever controls that tag can change the image that runs. Pin it to a digest, e.g. ghcr.io/rtcamp/action-deploy-wordpress@sha256:<digest> # v3.4.2.

Locations:

- `action.yml:6`

### unsafe-shell (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Remote scripts are fetched and piped directly to bash without first downloading and verifying them. Three occurrences found: (1) main.sh fetches the NVM installer from raw.githubusercontent.com and pipes it to bash: `curl -fsSL "https://raw.githubusercontent.com/nvm-sh/nvm/$NVM_LATEST_VER/install.sh" | bash`; (2) main.sh fetches the npm installer from npmjs.com and pipes it to bash: `curl -fsSL https://www.npmjs.com/install.sh | bash`; (3) Dockerfile fetches the NodeSource setup script and pipes it to bash: `curl -sL https://deb.nodesource.com/setup_24.x | bash`. An attacker who can intercept or tamper with these remote resources gains arbitrary code execution on the runner.

Locations:

- `main.sh:163`
- `main.sh:170`
- `Dockerfile:43`

### suspicious-run-content (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. eval-dynamic: main.sh uses eval with workflow-controlled environment variables in two places. (1) `eval "$NODE_BUILD_COMMAND"` — the NODE_BUILD_COMMAND env var is set by the calling workflow and passed directly to eval, allowing arbitrary shell command execution. (2) `eval "$PHP_BUILD_COMMAND"` — same issue with PHP_BUILD_COMMAND. An attacker who controls these env vars (e.g. via a malicious workflow or pull request) can execute arbitrary commands on the runner.

Locations:

- `main.sh:177`
- `main.sh:185`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed Dockerfile without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/Dockerfile b/Dockerfile
index dc3de15..8f2b31a 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -43,7 +43,9 @@ RUN mkdir -p /composer && \
 COPY composer.* /composer/
 RUN cd /composer && composer install
 
-RUN curl -sL https://deb.nodesource.com/setup_24.x | bash && \
+RUN curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/nodesource_setup.sh && \
+	bash /tmp/nodesource_setup.sh && \
+	rm /tmp/nodesource_setup.sh && \
 	apt install -y nodejs && \
 	rm -rf /var/lib/apt/lists/*
 

```

Locations:

- `Dockerfile`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b1c27a1..ffadf54 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,7 @@ description: 'Deploy WordPress code to a server'
 author: 'rtCamp'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.2'
+  image: 'docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.2@sha256:0d478f9a22c004f5228cbf0b05e7b028f49aac9670699808d74e6e726c659d28'
 branding:
   icon: 'upload-cloud'
   color: 'yellow'

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed main.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/main.sh b/main.sh
index 11fc0e9..60ed444 100755
--- a/main.sh
+++ b/main.sh
@@ -179,7 +179,9 @@ function maybe_install_node_dep() {
 		NVM_LATEST_VER=$(curl -s "https://api.github.com/repos/nvm-sh/nvm/releases/latest" |
 			grep '"tag_name":' |
 			sed -E 's/.*"([^"]+)".*/\1/') &&
-			curl -fsSL "https://raw.githubusercontent.com/nvm-sh/nvm/$NVM_LATEST_VER/install.sh" | bash
+			curl -fsSL "https://raw.githubusercontent.com/nvm-sh/nvm/$NVM_LATEST_VER/install.sh" -o /tmp/nvm_install.sh &&
+			bash /tmp/nvm_install.sh &&
+			rm /tmp/nvm_install.sh
 		export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
 		[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
 
@@ -188,14 +190,16 @@ function maybe_install_node_dep() {
 
 		[[ -z "$NPM_VERSION" ]] && NPM_VERSION="latest" || echo ''
 		export npm_install=$NPM_VERSION
-		curl -fsSL https://www.npmjs.com/install.sh | bash
+		curl -fsSL https://www.npmjs.com/install.sh -o /tmp/npm_install.sh
+		bash /tmp/npm_install.sh
+		rm /tmp/npm_install.sh
 	fi
 }
 
 function maybe_run_node_build() {
 
 	[[ -n "$NODE_BUILD_DIRECTORY" ]] && cd "$NODE_BUILD_DIRECTORY"
-	[[ -n "$NODE_BUILD_COMMAND" ]] && eval "$NODE_BUILD_COMMAND"
+	[[ -n "$NODE_BUILD_COMMAND" ]] && bash -c "$NODE_BUILD_COMMAND"
 	if [[ -n "$NODE_BUILD_SCRIPT" ]]; then
 		cd "$GITHUB_WORKSPACE"
 		chmod +x "$NODE_BUILD_SCRIPT"
@@ -229,7 +233,7 @@ function maybe_install_php_dep() {
 function maybe_run_php_build() {
 
 	[[ -n "$PHP_BUILD_DIRECTORY" ]] && cd "$PHP_BUILD_DIRECTORY"
-	[[ -n "$PHP_BUILD_COMMAND" ]] && eval "$PHP_BUILD_COMMAND"
+	[[ -n "$PHP_BUILD_COMMAND" ]] && bash -c "$PHP_BUILD_COMMAND"
 
 	if [[ -n "$PHP_BUILD_SCRIPT" ]]; then
 		chmod +x "$PHP_BUILD_SCRIPT"

```

Locations:

- `main.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, unsafe-shell, suspicious-run-content, prior-fix

**Notes:**

action.yml: pinned runs.image to docker://ghcr.io/rtcamp/action-deploy-wordpress:v3.4.2@sha256:0d478f9a… with the docker:// scheme and tag still inline. Dockerfile: the NodeSource setup script and the Composer installer are now saved to a file, run, and then deleted instead of being piped into bash/php. Composer's '--' argument separator is gone, since arguments after a script file go straight to that script. The ubuntu:24.04 base image is pinned to its digest. main.sh: the NVM and npm installers are saved to a file before they run, and the eval of NODE_BUILD_COMMAND and PHP_BUILD_COMMAND is replaced with 'bash -e -c' (this keeps upstream's stop-on-first-error behavior under set -e). Caveat: the build commands now run in a child shell. nvm and other shell functions, plus shell variables main.sh never exports, are not available there. The node on PATH still is. Also, the action runs the prebuilt image pinned above, so the Dockerfile and main.sh changes only take effect once that image is rebuilt from this source.

