<div align="center">

# 📚 EDUPDFS

**Encrypted Educational Content & CDN Repository for SarkariPrep (Android)**

![Content](https://img.shields.io/badge/Content-PDFs%20%7C%20HTML%20%7C%20Quizzes-3DDC84?style=for-the-badge)
![Encryption](https://img.shields.io/badge/Encryption-OpenSSL%20AES--256--CBC-blue?style=for-the-badge)
![Manifest](https://img.shields.io/badge/Auto--Sync-GitHub%20Actions-black?style=for-the-badge&logo=github)

</div>

---

## 📖 Overview

`EDUPDFS` hosts encrypted study PDFs, HTML notes, chapter-wise MCQ quizzes, and PYQ mock tests served via **jsDelivr CDN** (`cdn.jsdelivr.net/gh/Hiaashuu/EDUPDFS@main`) and **GitHub Raw** (`raw.githubusercontent.com/Hiaashuu/EDUPDFS/main`).

Every push of `.pdf`, `.html`, or `.htm` files to `main` triggers [`.github/workflows/update-manifest.yml`](.github/workflows/update-manifest.yml), which automatically regenerates `files_manifest.json`. The Android app reads `catalog.json` + `files_manifest.json` so empty/reserved folders remain hidden until content is added.

---

## 🗂️ Folder Structure

```text
EDUPDFS/
├── BOOKS/                      # Books & Practice
│   ├── COMPUTER/               #   01e.pdf..100e.pdf & HINDI/01h.pdf..100h.pdf
│   ├── ENGLISH/NOTES/          #   100RULES/, OWS/, IDIOMS/
│   ├── MATHS/                  #   Reserved: ARITHMETIC/, ADVANCE/, FORMULAS/
│   └── REASONING/              #   01.pdf..100.pdf
├── EXAMS/                      # Exam-specific PYQs, Notes & Practice
│   ├── BANKING/                #   Reserved: IBPS/, SBI/, RBI/
│   ├── RAILWAY/                #   GRADUATE/, UNDERGRADUATE/, GROUP_D/, NTPC/, ALP/
│   ├── SSC/                    #   CGL/, CHSL/, CPO/, MTS/, STENO/, NOTES/GK_GS/
│   └── UPSC/                   #   Reserved: CSE/, STATE_PSC/, CDS_NDA/, CAPF/
├── GK_GS/                      # General Knowledge & General Science
│   ├── CURRENT/                #   01e.pdf..100e.pdf & HINDI/01h.pdf..100h.pdf
│   ├── STATIC/                 #   ONELINER/, SPORTS/TERMS/
│   └── GENERAL_SCIENCE/        #   NCERT_NOTES/ + PHYSICS/, CHEMISTRY/, BIOLOGY/
├── QUIZZES/                    # Quizzes & Mock Tests
│   ├── CHAPTER/                #   index.json + subject MCQ JSONs
│   ├── PYQ_TESTS/              #   index.json + exam PYQ mock JSONs
│   └── HTML/                   #   HTML quiz files
├── catalog.json                # App section/subsection/folder-rule configuration
├── files_manifest.json         # Auto-generated list of all PDF & HTML files
└── EduPdfs_Folder_Guide.txt    # Detailed folder & naming guide
```

> See [`EduPdfs_Folder_Guide.txt`](EduPdfs_Folder_Guide.txt) for exact file-naming rules and all reserved folder paths.

---

## 🔐 Encryption & Security

All PDFs, JSONs, and HTML notes are encrypted before pushing using OpenSSL AES-256-CBC (`Salted__` header with PBKDF2-SHA256):

```bash
openssl enc -aes-256-cbc -pbkdf2 -iter 10000 -salt -pass pass:YOUR_PASSWORD -in input.pdf -out output.pdf
```

- Keep this repository public so **jsDelivr CDN** can serve assets globally.
- Never commit unencrypted sensitive assets, keystores, or personal access tokens.
