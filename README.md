# Mobile QR Scanner Quishing Dataset

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Dataset Size](https://img.shields.io/badge/Dataset-1000%20URLs-blue)
![Topic](https://img.shields.io/badge/Security-Quishing%20(QR%20Phishing)-red)

## 📌 Project Overview
This repository contains the evaluation dataset for our empirical security study on the effectiveness of mobile QR code scanners in detecting zero-day **QR Phishing (Quishing)** attacks. 

QR codes have become ubiquitous, yet many end-users and organizations implicitly trust the default scanning mechanisms provided by their smartphones. Our research evaluates whether these native and third-party scanners can adequately protect users from sophisticated phishing campaigns.

## 📊 Dataset Description
The dataset consists of **1,000 distinct URLs**, rigorously verified and tested to simulate a full zero-day quishing scenario. All URLs were verified absent from public blacklist databases at the time of testing.

- **Total Samples:** 1,000 URLs
- **Malicious (Phishing):** 850 URLs
- **Benign (Safe):** 150 URLs

### Attack Pattern Categorization
The malicious URLs are distributed across various evasion techniques and attack patterns to test the robustness of the scanners' internal validation logic:
1. **Typo Squatting** (e.g., subtle domain name manipulation)
2. **Mixed Content**
3. **Credential Harvesting**
4. **Suspicious TLDs**
5. **URL Shorteners**
6. **Exclusive Subdomains**

## 📱 Evaluated Scanners
We evaluated the following mobile QR code scanners (both built-in OS tools and third-party applications):

**Native / Built-in Scanners:**
- iOS Camera (Apple iPhone)
- Samsung Camera (Samsung Galaxy Series)
- Redmi Camera (Xiaomi / Redmi Series)
- Google Lens (Android Default)

**Third-Party Security Scanners:**
- Safe QR Code Reader (Android)
- QR Scan Shield (iOS)

## 💡 Key Findings
- **Typo Squatting Dominates:** Across all tested scanners, typo squatting remains the most dominant failure category, accounting for approximately 46% to 61% of all false negatives.
- **Native vs. Third-Party:** Native tools on flagship devices cannot ensure adequate phishing protection. While certain dedicated security scanners offer improved detection rates via heuristic analysis, others (such as the iOS third-party scanner evaluated) completely failed to detect threats (0.0% Recall).
- **Entry-Level Superiority:** Surprisingly, the native scanner on the entry-level device (Redmi) demonstrated superior phishing detection performance compared to the flagship devices from Samsung and Apple.

## 📂 Repository Structure
- `Scanner_Result_1000_latest.xlsx` - The primary dataset file containing the detailed logs, URLs, attack categories, and correct/incorrect detection classifications for each of the 6 evaluated scanners.
- `README.md` - This documentation file.

## 🛠️ Usage & Citation
This dataset is intended for academic research, threat intelligence modeling, and cybersecurity education.

If you use this dataset in your research, please consider citing our accompanying paper (Citation details will be updated upon publication).

---
*This repository is maintained as part of an academic research project in Computer Science.*
