# lbDMF 1.3.6 — 64-Bit Support, SQL Server Reverse Engineering & openSUSE Tumbleweed Packages

**lbDMF (Distributed Multiplatform Framework)** is an open-source, cross-platform C++ framework for **Model-Driven Software Development (MDSD)**, rapid database prototyping, and XSLT-based code generation.

Version **1.3.6** marks a major milestone following the 64-bit port and the migration of the full 25+ year development history to GitHub.

---

## 🚀 Highlights & What's New in 1.3.6

* **Restored Database Reverse Engineering:** Database schema inspection and model import are fully operational again—verified and tested against **Microsoft SQL Server**.
* **Automated openSUSE Tumbleweed Builds (OBS):** Integrated Open Build Service pipelines now build signed 32-bit and 64-bit `.rpm` packages for openSUSE Tumbleweed.
* **Fixed XSLT Import & Export:** Resolved property pane issues affecting XSLT import/export workflows in both 32-bit and 64-bit builds using **wxWidgets 3.2.2.1**.
* **Full GitHub Repository Sync:** Complete CVS commit history (5,100+ commits) is now mirrored on GitHub for easier code browsing, issue tracking, and community visibility.

---

## 📦 Download Pre-Built Binaries (SourceForge & OBS)

You don't need to compile from source to get started. Ready-to-run installers and packages are available here:

* **All Installers & Archives (SourceForge):**  
  👉 [Download lbDMF 1.3.6 on SourceForge](https://sourceforge.net/projects/lbdmf/files/lbdmf/lbDMF-1.3.6)
* **macOS (Apple Silicon / ARM):**  
  Includes an **Apple-signed `.dmg`** package.
* **Linux (openSUSE Tumbleweed):**  
  Install signed 32-bit or 64-bit `.rpm` packages directly via the [openSUSE Build Service Repository](https://build.opensuse.org/project/show/home:lollisoft) *(Import GPG key: `repomd.xml.key`)*.
* **Windows (32-bit & 64-bit):**  
  Standalone installers available on SourceForge *(Note: Windows binaries are currently unsigned; see below if you'd like to support code signing)*.

---

## 🧩 Ecosystem: Code Generators & Generated Apps

Explore dedicated generators and real-world applications built with **lbDMF**:

* **[CAB DevExpress Code Generator](https://sourceforge.net/projects/lbdmf/files/CodeGenerators/lbDMF-CAB-DevExpress-Generator-Compilation-NetFramework40-1.3.6.exe/download):**  
  Generates C# / DevExpress WinForms applications (based on the Composite UI Application Block) from UML models and database schemas—now supporting standalone local builds (`generate-local.xsl`) without requiring remote WCF services.
* **[Edwards Index App (with WCF)](https://github.com/lollisoft/EdwardsIndexApp):**  
  An N-tier (WCF) cross-reference ledger for text-critical Bible study with non-destructive QR-code indexing—generated (future) directly from a UML model (`EdwardsIndexApp.xmi`) using lbDMF.
* **[Edwards Index App (with WCF iso)](https://sourceforge.net/projects/lbdmf/files/EdwardsIndexAppIso):**  
  An N-tier (WCF) cross-reference ledger client application.

---

## 💖 Support the Project

lbDMF has been free and open source since 2003 (LGPLv2). Community contributions go directly toward renewing the annual **Certum OSS code-signing certificate (~30 €/year)** so future Windows installers can be officially signed without SmartScreen warnings:

* 👉 [Support via PayPal](https://paypal.me)

---

**Full Changelog:** Compare changes via tag `Release_1_3_6` or view `ChangeLog-basic.txt` in the repository root.

