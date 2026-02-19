# Build Doudou (Tauri) – GitHub Actions

This repo contains GitHub Actions workflows that clone the [doudou](https://gitlab.com/HttpAnimations/doudou) Tauri app from GitLab and build it for:

- **Linux** (Ubuntu)
- **Windows**
- **macOS**
- **iOS**
- **Android**

Builds are **unsigned** (no code signing). Artifacts are uploaded per platform.

## Triggers

- Push or PR to `main` / `master`
- Manual run via **Actions → Build Tauri (multi-platform) → Run workflow**

## Private GitLab repo

If the GitLab repo is private, add a [GitLab personal or project access token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) as a GitHub secret (e.g. `GITLAB_TOKEN`) and change the clone step to:

```yaml
- name: Clone GitLab repo
  run: git clone https://oauth2:${GITLAB_TOKEN}@gitlab.com/HttpAnimations/doudou repo
  env:
    GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}
```

## Artifacts

After a run, download artifacts from the Actions run page (e.g. `tauri-linux`, `tauri-windows`, `tauri-macos`, `tauri-ios`, `tauri-android`).
