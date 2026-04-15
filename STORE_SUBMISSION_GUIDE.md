# CopyCat — Store Submission Guide

This is a step-by-step guide to get CopyCat published on the **Mac App Store** and **Microsoft Store**.

---

## Part 1: Prerequisites (Both Stores)

### 1.1 — Host a Privacy Policy

Both stores require a publicly accessible privacy policy URL. Since CopyCat only stores clipboard content in local memory and transmits nothing, your policy can be simple.

**What to include:**
- The app accesses the system clipboard only when the user triggers a keyboard shortcut
- Clipboard content is stored in local memory only and is never transmitted, collected, or persisted to disk
- All data is lost when the app is closed
- No analytics, tracking, or third-party services are used

**Where to host it:**
- A GitHub Pages site (free) — e.g., `https://krisgreenwald.github.io/copycat/privacy`
- A simple static page on your personal site
- Notion public page (quick but less professional)

> ⚠️ Save this URL — you'll need it for both store submissions.

### 1.2 — Prepare Store Assets

Both stores need marketing materials. Prepare these before you start:

| Asset | Mac App Store | Microsoft Store |
|-------|--------------|-----------------|
| App Icon | 1024×1024 PNG (no transparency, no rounded corners) | 300×300 PNG minimum |
| Screenshots | 1280×800 or 1440×900 (at least 1, up to 10) | 1366×768 minimum (at least 1) |
| Description | Up to 4000 characters | Up to 10,000 characters |
| Keywords | Up to 100 characters total | Tags (selected from list) |
| Support URL | Required | Required |
| Category | Utilities (already configured) | Productivity > File Management |

**Screenshot tips:**
- Show the HUD with 3-4 slots filled
- Show the tray icon and menu
- Annotate with shortcut keys if desired
- Use a clean desktop background

### 1.3 — Prepare a Support URL

This can be a GitHub repository issues page, e.g.:
```
https://github.com/krisgreenwald/copycat/issues
```
Or a simple contact page on your site.

---

## Part 2: Mac App Store

### Step 2.1 — Apple Developer Account

1. Go to https://developer.apple.com/account
2. Enroll in the **Apple Developer Program** ($99/year)
3. Wait for approval (usually 24-48 hours)

### Step 2.2 — Create Certificates

You need **two** certificates. Go to https://developer.apple.com/account/resources/certificates/list

**Certificate A — Apple Distribution:**
1. Click the **+** button
2. Select **Apple Distribution**
3. Follow instructions to create a Certificate Signing Request (CSR) using Keychain Access:
   - Open **Keychain Access** → Certificate Assistant → Request a Certificate from a Certificate Authority
   - Enter your email, leave CA Email blank, select **Saved to disk**
4. Upload the CSR, download the certificate, double-click to install in Keychain

**Certificate B — Mac Installer Distribution:**
1. Click **+** again
2. Select **Mac Installer Distribution**
3. Use the same CSR or create a new one
4. Download and install in Keychain

**Verify installation:**
```bash
security find-identity -v -p codesigning
```
You should see entries like:
```
1) ABCDEF1234 "Apple Distribution: Kris Greenwald (TEAM_ID)"
2) FEDCBA5678 "3rd Party Mac Developer Installer: Kris Greenwald (TEAM_ID)"
```

### Step 2.3 — Register Your App ID

1. Go to https://developer.apple.com/account/resources/identifiers/list
2. Click **+** → select **App IDs** → **App**
3. Enter:
   - **Description**: CopyCat
   - **Bundle ID**: Select **Explicit**, enter `com.krisgreenwald.copycat`
4. Under **Capabilities**, you don't need to enable anything special
5. Click **Register**

### Step 2.4 — Create Provisioning Profile

1. Go to https://developer.apple.com/account/resources/profiles/list
2. Click **+**
3. Select **Mac App Store Connect** under Distribution
4. Select your App ID (`com.krisgreenwald.copycat`)
5. Select your **Apple Distribution** certificate
6. Name it: `CopyCat MAS Distribution`
7. Download the `.provisionprofile` file
8. Copy it into the project:
   ```bash
   cp ~/Downloads/CopyCat_MAS_Distribution.provisionprofile \
      ~/Documents/CopyCatApp/src-tauri/embedded.provisionprofile
   ```

### Step 2.5 — Update Signing Config

Edit `src-tauri/tauri.appstore.conf.json` with your real values:

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "bundle": {
    "macOS": {
      "entitlements": "entitlements.plist",
      "signingIdentity": "Apple Distribution: Kris Greenwald (YOUR_TEAM_ID)",
      "providerShortName": "YOUR_TEAM_ID"
    },
    "targets": ["app"]
  }
}
```

Replace:
- `YOUR_TEAM_ID` — find this at https://developer.apple.com/account → Membership Details

### Step 2.6 — Build for Mac App Store

```bash
cd ~/Documents/CopyCatApp

# Build with the App Store config overlay
npm run tauri build -- --config src-tauri/tauri.appstore.conf.json
```

The signed `.app` bundle will be in `src-tauri/target/release/bundle/macos/`.

### Step 2.7 — Create the Installer Package (.pkg)

The Mac App Store requires a `.pkg` installer, not a `.app` bundle:

```bash
# Replace paths and identity names with your actual values
productbuild --sign "3rd Party Mac Developer Installer: Kris Greenwald (TEAM_ID)" \
  --component src-tauri/target/release/bundle/macos/CopyCat.app /Applications \
  CopyCat.pkg
```

### Step 2.8 — Validate Before Uploading

```bash
xcrun altool --validate-app --file CopyCat.pkg \
  --type macos \
  --apiKey YOUR_API_KEY \
  --apiIssuer YOUR_API_ISSUER
```

Or use the **Transporter** app (download from the Mac App Store) — it has a drag-and-drop GUI.

### Step 2.9 — Create App Store Connect Listing

1. Go to https://appstoreconnect.apple.com
2. Click **My Apps** → **+** → **New App**
3. Fill in:
   - **Platform**: macOS
   - **Name**: CopyCat
   - **Primary Language**: English
   - **Bundle ID**: `com.krisgreenwald.copycat`
   - **SKU**: `copycat-clipboard-manager` (internal, anything unique)
4. Fill out the **App Information** tab:
   - Privacy Policy URL
   - Category: Utilities
5. Fill out the **Pricing and Availability** tab
6. Go to the version page and fill in:
   - Screenshots
   - Description
   - Keywords
   - Support URL
   - **Review Notes** — this is critical for a clipboard app:

> **Suggested Review Notes:**
>
> CopyCat is a clipboard slot manager. It does NOT monitor or record the clipboard in the background.
>
> How to test:
> 1. Launch the app — it appears as a tray icon in the menu bar
> 2. Copy some text in any app (Cmd+C)
> 3. Press Cmd+Shift+1 to save the clipboard content to slot 1
> 4. The HUD will briefly appear showing slot 1 is saved
> 5. Copy different text, then press Cmd+Shift+2 to save to slot 2
> 6. Press Cmd+Option+1 to recall slot 1 to the clipboard
> 7. Paste (Cmd+V) to verify slot 1's content was restored
>
> The app only reads the clipboard when the user explicitly triggers a save shortcut. All data stays in local memory and is cleared when the app quits.

7. Complete the **App Privacy** questionnaire:
   - Data type: **Other Data** → **Clipboard data**
   - Usage: **App Functionality**
   - NOT linked to identity, NOT used for tracking

### Step 2.10 — Upload and Submit

1. Open **Transporter** (or use `xcrun altool --upload-app`)
2. Drag your `CopyCat.pkg` into Transporter
3. Click **Deliver**
4. Wait for processing (10-30 minutes)
5. Go back to App Store Connect → select the build
6. Click **Submit for Review**

**Review typically takes 1-3 days.** Common rejection reasons:
- Incomplete privacy information
- App not functional (make sure tray icon works)
- Missing usage descriptions

---

## Part 3: Microsoft Store

### Step 3.1 — Microsoft Partner Center Account

1. Go to https://partner.microsoft.com/dashboard
2. Sign in with your Microsoft account
3. Register as an individual developer (free as of 2025)
4. Complete tax profile (W-9 for US residents or W-8BEN for international)

### Step 3.2 — Reserve Your App Name

1. In Partner Center, go to **Apps and Games**
2. Click **New product** → **App**
3. Reserve the name **CopyCat** (or "CopyCat Clipboard Manager" if taken)

### Step 3.3 — Get a Code Signing Certificate (for EXE/MSI route)

**Option A — Use the Store's signing (MSIX route):**
If you package as MSIX, Microsoft signs it for you. Skip the certificate.

**Option B — Use your own certificate (EXE/MSI route):**
1. Purchase an EV or standard code signing certificate from:
   - DigiCert (~$400/year for EV)
   - Sectigo (~$200/year for standard)
   - SSL.com (~$250/year)
2. After receiving the certificate, add to your Tauri config:
   ```json
   {
     "bundle": {
       "windows": {
         "certificateThumbprint": "YOUR_CERT_THUMBPRINT",
         "digestAlgorithm": "sha256",
         "timestampUrl": "http://timestamp.digicert.com"
       }
     }
   }
   ```

### Step 3.4 — Build for Microsoft Store

You need a Windows machine (or Windows VM/CI) for this step.

```bash
cd ~/Documents/CopyCatApp  # or equivalent Windows path

# Build with the Microsoft Store config overlay
npm run tauri build -- --config src-tauri/tauri.microsoftstore.conf.json
```

This produces an `.msi` or `.exe` installer in `src-tauri/target/release/bundle/msi/` or `nsis/`.

### Step 3.5 — Option A: Convert to MSIX (Recommended)

MSIX is preferred because Microsoft auto-signs it and it supports auto-updates.

1. Download the **MSIX Packaging Tool** from the Microsoft Store
2. Open it and select **Application package**
3. Select your built `.msi` or `.exe` as the installer
4. Walk through the wizard:
   - **Package name**: `CopyCat`
   - **Publisher**: Must match your Partner Center publisher identity
   - **Version**: `1.0.0.0` (4-part version for MSIX)
5. Complete the packaging
6. Output: a signed `.msix` file

**Alternative — command-line approach:**
```powershell
# Create app manifest, then package:
MakeAppx.exe pack /d .\AppxContent /p CopyCat.msix
```

### Step 3.5 — Option B: Submit EXE/MSI Directly

If you skip MSIX, you can submit the signed `.msi` directly. It must be code-signed with your certificate.

### Step 3.6 — Create Store Listing

In Partner Center, go to your reserved app and fill in:

1. **Properties**:
   - Category: **Utilities & Tools**
   - System requirements: Windows 10 version 1803+ (for WebView2)

2. **Pricing and availability**:
   - Free or paid
   - Market selection

3. **Age ratings**:
   - Complete the IARC questionnaire (CopyCat has no objectionable content — this should be quick)

4. **Store listings** (per language):
   - **Description**: Explain what CopyCat does, how the shortcuts work
   - **Screenshots**: At least 1 at 1366×768 or larger
   - **Privacy policy URL**: Same one you created earlier
   - **Support contact info**

5. **Packages**:
   - Upload your `.msix`, `.msi`, or `.exe`
   - Architecture: x64 (and ARM64 if you build for it)

### Step 3.7 — Submit for Certification

1. Review all sections — Partner Center will show warnings for incomplete fields
2. Click **Submit to the Store**
3. Certification typically takes 1-5 business days
4. You'll get an email when approved or if changes are needed

**Common rejection reasons:**
- App crashes on launch (test on a clean Windows install!)
- Missing WebView2 runtime (the offline installer config handles this)
- Publisher name matches product name (they must differ)
- Missing privacy policy

---

## Part 4: Post-Submission Checklist

### After Approval

- [ ] Verify the app downloads and installs correctly from each store
- [ ] Test the full workflow on a clean machine (copy → save → recall → paste)
- [ ] Monitor reviews and support channels for issues

### For Updates

**Mac App Store:**
```bash
# Bump version in tauri.conf.json and Cargo.toml, then:
npm run tauri build -- --config src-tauri/tauri.appstore.conf.json
# Re-package, re-upload via Transporter, submit new version in App Store Connect
```

**Microsoft Store:**
```bash
# Bump version, then:
npm run tauri build -- --config src-tauri/tauri.microsoftstore.conf.json
# Re-package MSIX if applicable, upload new package in Partner Center
```

> Keep version numbers in sync across `tauri.conf.json`, `Cargo.toml`, and `package.json`.

---

## Quick Reference: File Locations

| File | Purpose |
|------|---------|
| `src-tauri/tauri.conf.json` | Main app config (version, identifier, CSP, icons) |
| `src-tauri/tauri.appstore.conf.json` | Mac App Store signing overrides |
| `src-tauri/tauri.microsoftstore.conf.json` | Windows Store WebView2 config |
| `src-tauri/entitlements.plist` | macOS sandbox entitlements |
| `src-tauri/Info.plist` | macOS export compliance, category, LSUIElement |
| `src-tauri/embedded.provisionprofile` | Your provisioning profile (you create this) |

---

## Estimated Costs

| Item | Cost |
|------|------|
| Apple Developer Program | $99/year |
| Microsoft Partner Center (individual) | Free |
| Code signing certificate (Windows, if not using MSIX) | $200-400/year |
| Privacy policy hosting (GitHub Pages) | Free |
| **Total minimum (Mac only)** | **$99/year** |
| **Total minimum (both stores, MSIX route)** | **$99/year** |
| **Total with Windows code signing** | **$299-499/year** |
