# OpenCloud Deployment & Maintenance

Git-ops friendly OpenCloud stack deployed via Komodo and driven entirely by environment variables (`.env`), running under `0:0` (`root`) for backup consistency.

---

## 1. Checking the Current Docker Release Train

OpenCloud publishes two separate Docker repositories on Docker Hub depending on the release channel:

* **Stable Release Train (Recommended):** `opencloudeu/opencloud`
* **Rolling Release Train:** `opencloudeu/opencloud-rolling`

### Where to Check Active Tags & Releases

1. **Docker Hub Tags (Live Image Tags):**
   * Stable tags: `https://hub.docker.com/r/opencloudeu/opencloud/tags`
   * Rolling tags: `https://hub.docker.com/r/opencloudeu/opencloud-rolling/tags`
2. **GitHub Releases (Changelogs & Release Notes):**
   * `https://github.com/opencloud-eu/opencloud/releases`
3. **Official Upgrade Docs:**
   * `https://docs.opencloud.eu/docs/admin/maintenance/upgrade/upgrade-guide/`

### Tag Naming Convention

* **`9` (Major Train):** Follows the latest patch in the `9.x` stable series automatically on pull/redeploy (currently configured via `OC_DOCKER_TAG=9`).
* **`9.1` (Minor Train):** Pins to a specific minor series while still receiving patch updates (`9.1.x`).
* **`9.1.2` (Exact Version):** Pins to a specific release build.
* **`latest`:** Points to the newest stable release across major trains.

> **Before bumping a major/minor tag:** Check `opencloud init --diff` against `/etc/opencloud` or review the GitHub release notes for new required environment variables or config schema changes.

---

## 2. Installing & Managing OpenCloud Apps

OpenCloud web apps/extensions are loaded from the persistent `/apps` volume mounted into the `opencloud` container. Because the container runs as `0:0`, all extracted app folders must be owned by `root:root` (`0:0`).

### App Catalog

Browse official and community extensions at:

* `https://github.com/opencloud-eu/awesome-apps`

### How to Add an App

1. **Download the release archive** (`.zip` or `.tar.gz`) from the app's GitHub Releases page onto the Docker host.
2. **Extract into the persistent `/apps` host directory** (adjust the path to match your `/opt/stackvolumes/.../apps` mount):
   ```
   unzip excalidraw-1.3.0.zip -d /opt/stackvolumes/opencloud/apps/
   ```

   ```bash
   cd /opt/stackvolumes/opencloud/apps
   unzip /tmp/<app-release>.zip


   ```

3. **Ensure `0:0` ownership and readable permissions** (required since the stack runs as `0:0` and serves static assets):

   ```bash
   chown -R 0:0 /opt/stackvolumes/opencloud/apps/<app-folder>
   chmod -R u=rwX,go=rX /opt/stackvolumes/opencloud/apps/<app-folder>
   ```

4. **Verify the directory structure:**
   * Confirm the extracted directory sits directly inside `/apps/<app-name>/` (containing `manifest.json` / JS bundle files, not nested inside an extra wrapper folder).
5. **Reload OpenCloud in the browser:**
   * OpenCloud picks up new directories in `/apps` dynamically without requiring a container restart (hard-reload with `Ctrl+Shift+R` if browser cache holds the old asset list).
   * If the app embeds external frames, scripts, or APIs (such as `diagrams.net` or a companion backend), add its domain to the inline `csp.yaml` block in `docker-compose.yml` and redeploy.

### How to Remove an App

1. **Delete its directory** from the host `/apps` mount:

   ```bash
   rm -rf /opt/stackvolumes/opencloud/apps/<app-folder>
   ```

2. **Hard-reload the browser** (`Ctrl+Shift+R`).