# IkiruApp — iOS

Aplikasi iOS yang membuka [ikiru.id](https://ikiru.id) dengan **ad blocker bawaan**.

- Blokir jaringan iklan (Google Ads, Taboola, Outbrain, dll) menggunakan WebKit Content Blocker
- Sembunyikan elemen iklan via CSS injection
- Navigasi back/forward/reload/home
- iOS 15+ | Swift + SwiftUI

---

## Struktur File

```
IkiruApp/
├── IkiruApp.xcodeproj/
│   └── project.pbxproj
├── IkiruApp/
│   ├── AppMain.swift          ← Entry point app
│   ├── ContentView.swift      ← UI utama (WebView + nav bar)
│   ├── WebView.swift          ← WKWebView wrapper
│   ├── AdBlocker.swift        ← Logic ad blocking
│   ├── blockerList.json       ← Daftar domain iklan yang diblokir
│   ├── Info.plist
│   └── Assets.xcassets/
└── .github/workflows/
    └── build-ipa.yml          ← GitHub Actions untuk build IPA
```

---

## Cara Pakai

### 1. Push ke GitHub

```bash
cd IkiruApp
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

### 2. Build IPA via GitHub Actions

Setelah push, GitHub Actions otomatis build. Buka tab **Actions** di repo, tunggu workflow selesai, lalu download artifact **IkiruApp-IPA**.

> IPA yang dihasilkan adalah **unsigned** (tanpa Apple Developer signing). Cocok untuk sideload via:
> - [AltStore](https://altstore.io)
> - [Sideloadly](https://sideloadly.io)
> - [TrollStore](https://github.com/opa334/TrollStore) (iOS 14–16.6.1)

### 3. Jika ingin publish ke App Store

Kamu butuh **Apple Developer Account** ($99/tahun).  
Uncomment bagian **Opsi B** di `.github/workflows/build-ipa.yml` dan tambahkan secrets berikut di GitHub repo:

| Secret | Isi |
|--------|-----|
| `BUILD_CERTIFICATE_BASE64` | `.p12` certificate (base64) |
| `P12_PASSWORD` | Password certificate |
| `BUILD_PROVISION_PROFILE_BASE64` | Provisioning profile (base64) |
| `KEYCHAIN_PASSWORD` | Password bebas untuk keychain sementara |

---

## Buka di Xcode (opsional)

```bash
open IkiruApp.xcodeproj
```

Pilih target device/simulator, lalu ⌘+R untuk run langsung.

---

## Cara export certificate ke base64 (untuk GitHub Secrets)

```bash
# Export .p12 dari Keychain Access, lalu:
base64 -i Certificates.p12 | pbcopy
# Paste ke GitHub Secret BUILD_CERTIFICATE_BASE64

# Export .mobileprovision:
base64 -i MyProfile.mobileprovision | pbcopy
# Paste ke GitHub Secret BUILD_PROVISION_PROFILE_BASE64
```
