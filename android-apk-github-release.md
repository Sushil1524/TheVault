# 🚀 Android APK GitHub Release Guide

> A complete practical guide and cheatsheet to automate building, signing, and publishing Android APK releases to GitHub Releases using GitHub Actions.

---

# Table of Contents

- [1. Prerequisites & Overview](#1--prerequisites--overview)
- [2. Keystore Generation & Base64 Encoding](#2--keystore-generation--base64-encoding)
- [3. GitHub Repository Secrets & Permissions](#3--github-repository-secrets--permissions)
- [4. Complete GitHub Actions Release Workflow](#4-️-complete-github-actions-release-workflow)
- [5. Triggering Releases (Git Tags vs Manual Dispatch)](#5-️-triggering-releases-git-tags-vs-manual-dispatch)
- [6. APK Signing & Verification Methods](#6-️-apk-signing--verification-methods)
- [7. Automated Release Notes & Checksums](#7--automated-release-notes--checksums)
- [8. Troubleshooting & Common Errors](#8--troubleshooting--common-errors)

---

# 1. Prerequisites & Overview

<details>
<summary>Click to expand</summary>

### What This Pipeline Does
1. Triggers automatically when a version tag (e.g. `v1.0.0`) is pushed or manually via `workflow_dispatch`.
2. Sets up JDK 17 and caches Gradle dependencies.
3. Decodes the encrypted Android release keystore from GitHub Secrets.
4. Builds the release APK (`./gradlew assembleRelease`).
5. Signs the APK with `apksigner` (or verifies Gradle signing) and computes SHA-256 checksums.
6. Uploads build artifacts to GitHub Actions run storage.
7. Publishes a new **GitHub Release** with the final signed `.apk`, checksums, and auto-generated changelog.

### Requirements
- Android project with Gradle wrapper (`gradlew`).
- A release keystore (`.jks` or `.keystore`).
- GitHub repository with administrator access to configure Secrets and Workflow Permissions.

</details>

---

# 2. Keystore Generation & Base64 Encoding

<details>
<summary>Click to expand</summary>

### Step 1: Generate a Keystore (if you don't have one)
Run in your terminal (JDK `keytool` must be in your PATH):

#### Option A: Interactive (prompts you for passwords)
If you omit the password flags, `keytool` will interactively prompt you in your terminal to set the **keystore password** and the **alias key password**:
```bash
keytool -genkey -v -keystore release-key.jks \
  -alias my-key-alias \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -storetype JKS
```
*Prompt order in terminal:*
1. `Enter keystore password:` ➔ this is your `KEYSTORE_PASSWORD`
2. `Re-enter new password:`
3. Name / Organization questions (press Enter or fill in)
4. `Enter key password for <my-key-alias> (RETURN if same as keystore password):` ➔ this is your `KEY_PASSWORD`

---

#### Option B: Non-Interactive (Specify passwords in the command)
Use the `-storepass` (keystore password) and `-keypass` (alias key password) flags directly:
```bash
keytool -genkey -v -keystore release-key.jks \
  -alias my-key-alias \
  -storepass "ExampleStorePass123" \
  -keypass "ExampleKeyPass123" \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -storetype JKS
```

> **Note:**
> - `-storepass` = Keystore password (`KEYSTORE_PASSWORD` secret)
> - `-keypass` = Alias key password (`KEY_PASSWORD` secret)
> - Many setups use the same password for both `-storepass` and `-keypass`.

### Step 2: Convert Keystore to Base64
GitHub Secrets cannot store binary files directly. Convert your `.jks` file into a single-line Base64 string.

#### Windows (PowerShell):
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release-key.jks")) | Set-Content -NoNewline "keystore_base64.txt"
```

#### Linux:
```bash
base64 -w 0 release-key.jks > keystore_base64.txt
```

#### macOS:
```bash
base64 -i release-key.jks -o keystore_base64.txt
```

> ⚠️ **Important:** Ensure the base64 string is a single line without inadvertent line breaks or spaces.

### Step 3: Test Decoding Locally (Optional Verification)
```bash
# Linux/macOS
echo "<PASTE_BASE64>" | base64 --decode > test-key.jks

# Windows PowerShell
[IO.File]::WriteAllBytes("test-key.jks", [Convert]::FromBase64String((Get-Content "keystore_base64.txt")))
```

</details>

---

# 3. GitHub Repository Secrets & Permissions

<details>
<summary>Click to expand</summary>

### Repository Secrets Setup
Navigate to: **Settings > Secrets and variables > Actions > New repository secret**

| Secret Name | Description | Example / Value |
| :--- | :--- | :--- |
| `KEYSTORE_BASE64` | Content of `keystore_base64.txt` | `MIIJnAIBAzCCC...` |
| `KEYSTORE_PASSWORD` | Password for your Keystore file | `MySuperSecretStorePass` |
| `KEY_ALIAS` | Alias name created in your keystore | `my-key-alias` |
| `KEY_PASSWORD` | Password for the key alias | `MySuperSecretKeyPass` |
| `BACKUP_SECRET_KEY` *(Optional)* | Any custom Gradle build property | `some-build-time-token` |

---

### Workflow Write Permissions (CRITICAL)
By default, `GITHUB_TOKEN` has read-only access. You **MUST** enable write permissions to allow GitHub Actions to create releases and upload files.

1. Go to **Settings > Actions > General**.
2. Scroll to **Workflow permissions**.
3. Select **Read and write permissions**.
4. Check **Allow GitHub Actions to create and approve pull requests** (optional).
5. Click **Save**.

Alternatively, set explicit permissions in your YAML file:
```yaml
permissions:
  contents: write
```

</details>

---

# 4. Complete GitHub Actions Release Workflow

Save this file to `.github/workflows/android-release.yml` in your repository root.

```yaml
name: Android Release APK

on:
  # Manual trigger with custom options
  workflow_dispatch:
    inputs:
      release_title:
        description: 'Release Title (e.g. v1.0.0 Initial Release)'
        required: false
        default: ''
      is_prerelease:
        description: 'Mark as pre-release?'
        required: false
        type: boolean
        default: false

  # Trigger automatically on version tag pushes
  push:
    tags:
      - 'v*'

# Required to create releases and upload assets
permissions:
  contents: write

jobs:
  build_and_release:
    name: Build & Publish Release APK
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Full history for accurate changelog generation

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Decode signing keystore
        env:
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
        run: |
          if [ -z "$KEYSTORE_BASE64" ]; then
            echo "ERROR: KEYSTORE_BASE64 secret is not set!"
            exit 1
          fi
          echo "$KEYSTORE_BASE64" | base64 --decode > release-key.jks

      - name: Build Release APK with Gradle
        env:
          STORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: ./gradlew assembleRelease

      - name: Prepare & Sign APK with apksigner
        run: |
          BUILD_DIR="app/build/outputs/apk/release"
          LATEST_BUILD_TOOLS=$(ls $ANDROID_HOME/build-tools | sort -V | tail -n 1)
          APKSIGNER="$ANDROID_HOME/build-tools/$LATEST_BUILD_TOOLS/apksigner"

          echo "Using Android Build Tools: $LATEST_BUILD_TOOLS"

          if [ -f "$BUILD_DIR/app-release.apk" ]; then
            echo "Signed APK found from Gradle build."
            cp "$BUILD_DIR/app-release.apk" "$BUILD_DIR/Final-App-Release.apk"
          elif [ -f "$BUILD_DIR/app-release-unsigned.apk" ]; then
            echo "Unsigned APK found. Signing with apksigner..."
            $APKSIGNER sign \
              --ks release-key.jks \
              --ks-key-alias "${{ secrets.KEY_ALIAS }}" \
              --ks-pass pass:"${{ secrets.KEYSTORE_PASSWORD }}" \
              --key-pass pass:"${{ secrets.KEY_PASSWORD }}" \
              --out "$BUILD_DIR/Final-App-Release.apk" \
              "$BUILD_DIR/app-release-unsigned.apk"
          else
            echo "ERROR: No APK found in $BUILD_DIR"
            exit 1
          fi

      - name: Verify APK signature
        run: |
          LATEST_BUILD_TOOLS=$(ls $ANDROID_HOME/build-tools | sort -V | tail -n 1)
          APKSIGNER="$ANDROID_HOME/build-tools/$LATEST_BUILD_TOOLS/apksigner"
          $APKSIGNER verify --verbose app/build/outputs/apk/release/Final-App-Release.apk

      - name: Generate SHA-256 Checksum
        run: |
          cd app/build/outputs/apk/release
          sha256sum Final-App-Release.apk > Final-App-Release.apk.sha256
          echo "SHA256: $(cat Final-App-Release.apk.sha256)"

      - name: Upload APK artifact to GitHub Actions
        uses: actions/upload-artifact@v4
        with:
          name: Final-App-Release
          path: |
            app/build/outputs/apk/release/Final-App-Release.apk
            app/build/outputs/apk/release/Final-App-Release.apk.sha256
          retention-days: 30

      - name: Publish GitHub Release
        if: startsWith(github.ref, 'refs/tags/') || github.event_name == 'workflow_dispatch'
        uses: softprops/action-gh-release@v2
        with:
          name: ${{ inputs.release_title || github.ref_name }}
          tag_name: ${{ github.ref_name }}
          prerelease: ${{ inputs.is_prerelease || false }}
          draft: false
          generate_release_notes: true
          files: |
            app/build/outputs/apk/release/Final-App-Release.apk
            app/build/outputs/apk/release/Final-App-Release.apk.sha256
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

# 5. Triggering Releases (Git Tags vs Manual Dispatch)

<details>
<summary>Click to expand</summary>

### Method 1: Git Tag (Recommended & Standard)
Publishing a Git tag automatically creates a corresponding GitHub Release with that version name.

```bash
# 1. Commit and push all changes
git add .
git commit -m "chore: bump version to v1.0.0"
git push origin main

# 2. Create an annotated git tag
git tag -a v1.0.0 -m "Release v1.0.0"

# 3. Push the tag to GitHub (Triggers workflow)
git push origin v1.0.0
```

#### How to Delete a Tag (if made by mistake)
```bash
# Delete local tag
git tag -d v1.0.0

# Delete remote tag on GitHub
git push origin --delete v1.0.0
```

---

### Method 2: Manual UI Trigger (`workflow_dispatch`)
1. Go to your repository on GitHub.
2. Click the **Actions** tab.
3. Select **Android Release APK** from the left sidebar.
4. Click **Run workflow**.
5. Select the branch (e.g. `main`), enter an optional Release Title, choose pre-release status, and click **Run workflow**.

---

### Method 3: GitHub CLI (`gh`)
```bash
# Trigger workflow directly from command line
gh workflow run android-release.yml \
  -f release_title="v1.0.0 Hotfix" \
  -f is_prerelease=false
```

</details>

---

# 6. APK Signing & Verification Methods

<details>
<summary>Click to expand</summary>

There are two primary ways to sign your release APK in Android:

### Option A: Via `apksigner` in GitHub Action (Used in our workflow)
- Doesn't require modifying `app/build.gradle`.
- Keeps signing credentials completely out of source code and Gradle files.
- Gradle outputs `app-release-unsigned.apk` which `apksigner` signs using decoded `release-key.jks`.

### Option B: Via `signingConfigs` in `app/build.gradle`
If you prefer Gradle to sign automatically during `assembleRelease`, configure `app/build.gradle`:

```groovy
android {
    ...
    signingConfigs {
        release {
            storeFile file("${System.getenv('GITHUB_WORKSPACE') ?: '.'}/release-key.jks")
            storePassword System.getenv("STORE_PASSWORD")
            keyAlias System.getenv("KEY_ALIAS")
            keyPassword System.getenv("KEY_PASSWORD")
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### Checking APK Signature Locally
```bash
$ANDROID_HOME/build-tools/<version>/apksigner verify --verbose Final-App-Release.apk
```
Expected output:
```text
Verifies
Verified using v1 scheme (JAR signing): true
Verified using v2 scheme (APK Signature Scheme v2): true
Verified using v3 scheme (APK Signature Scheme v3): true
```

</details>

---

# 7. Automated Release Notes & Checksums

<details>
<summary>Click to expand</summary>

### 1. Auto-Generated Release Notes
Using `generate_release_notes: true` in `softprops/action-gh-release@v2` instructs GitHub to:
- Compare commits between the current tag and previous tag.
- Categorize merged pull requests and commit authors.
- Automatically link issues and contributors.

### Customizing Release Notes with `.github/release.yml`
Create a `.github/release.yml` to categorize changes:

```yaml
changelog:
  categories:
    - title: 'Features'
      labels:
        - 'enhancement'
        - 'feature'
    - title: 'Bug Fixes'
      labels:
        - 'bug'
        - 'fix'
    - title: 'Maintenance & Dependencies'
      labels:
        - 'dependencies'
        - 'chore'
```

### 2. SHA-256 Checksums
Publishing `.sha256` files allows users and automated installers (like Obtainium or F-Droid) to verify file integrity:
```bash
# Verify on Linux / macOS
sha256sum -c Final-App-Release.apk.sha256

# Verify on Windows (PowerShell)
Get-FileHash .\Final-App-Release.apk -Algorithm SHA256
```

</details>

---

# 8. Troubleshooting & Common Errors

<details>
<summary>Click to expand</summary>

### 1. `HTTP 403: Resource not accessible by integration`
* **Cause:** The workflow `GITHUB_TOKEN` does not have write permissions to create a Release.
* **Fix:** Add this block at the top of your workflow YAML:
  ```yaml
  permissions:
    contents: write
  ```
  And check **Settings > Actions > General > Workflow permissions** is set to **Read and write permissions**.

---

### 2. `Keystore was tampered with, or password was incorrect`
* **Cause:** Corrupted base64 encoding, newline characters inserted, or mismatched passwords.
* **Fix:**
  - On Windows PowerShell, encode without newlines:
    ```powershell
    [Convert]::ToBase64String([IO.File]::ReadAllBytes("release-key.jks")) | Set-Content -NoNewline "keystore_base64.txt"
    ```
  - On Linux, use `base64 -w 0 release-key.jks`.
  - Re-check `KEYSTORE_PASSWORD` and `KEY_PASSWORD` in repository secrets.

---

### 3. `Execution failed for task ':app:stripReleaseDebugSymbols'` or Out of Memory
* **Cause:** Gradle daemon run out of RAM in GitHub runner.
* **Fix:** Add JVM memory args to `gradle.properties`:
  ```properties
  org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=1024m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
  ```

---

### 4. `apksigner: command not found`
* **Cause:** Using raw `apksigner` without specifying Android SDK build-tools directory.
* **Fix:** Locate dynamically as done in our workflow:
  ```bash
  LATEST_BUILD_TOOLS=$(ls $ANDROID_HOME/build-tools | sort -V | tail -n 1)
  $ANDROID_HOME/build-tools/$LATEST_BUILD_TOOLS/apksigner verify ...
  ```

---

### 5. `No APK found in app/build/outputs/apk/release`
* **Cause:** Gradle failed during `assembleRelease` or output path differs (e.g. flavored builds like `app/build/outputs/apk/flavor/release`).
* **Fix:** Run `./gradlew assembleRelease --stacktrace` locally to check build path, or support flavor paths:
  ```bash
  find app/build/outputs/apk -name "*.apk"
  ```

</details>

