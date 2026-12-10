# OFFLINE-CAMPUS-FIRST-AID-ASSISTANT
Offline-first Android first-aid &amp; campus emergency assistant for GNIOT featuring 1-tap 112 SOS, GPS beacon, offline CPR/first-aid protocols, Gemini AI triage, clinic booking, and a biometric AES-256 Medical ID.
<div align="center">

# 🏥 Offline Campus First-Aid Assistant (`GNIOT First Aid`)

[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%26%20M3-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![AI](https://img.shields.io/badge/AI-Gemini%20API-8E75B2?style=for-the-badge&logo=googlegini&logoColor=white)](https://ai.google.dev/)
[![Download APK](https://img.shields.io/badge/Download-Android%20APK-FF6F00?style=for-the-badge&logo=googledrive&logoColor=white)](#📲-download--try-the-app)

**An offline-first Android emergency response and campus healthcare companion built for Greater Noida Institute of Technology (GNIOT).**

Developed as part of the **Innovation & Design Thinking Lab (AID 151)** curriculum (Session 2026–2027) under **Dr. A.P.J. Abdul Kalam Technical University (AKTU)**.

[📲 Download APK](#📲-download--try-the-app) • [✨ Key Features](#✨-key-features) • [🏗️ Architecture](#🏗️-system-architecture) • [🚀 Getting Started](#🚀-getting-started-build-from-source) • [👥 Team](#👥-team-members--contributions)

</div>

---

## 📖 Overview

**GNIOT First Aid** brings step-by-step emergency first-aid guidance, one-tap **112 SOS & campus ambulance calling**, a real-time **GPS SOS beacon**, **campus clinic appointment booking**, an **AI Doctor Assistant**, and an **AES-256-GCM encrypted Medical ID** into one unified application—ensuring life-saving guidance remains accessible even in zero-signal campus zones.

---

## 📑 Table of Contents

- [📲 Download & Try the App](#📲-download--try-the-app)
- [✨ Key Features](#✨-key-features)
- [🏗️ System Architecture](#🏗️-system-architecture)
- [🛠️ Data Storage & Tech Stack](#🛠️-data-storage--tech-stack)
- [🔒 Security & Privacy](#🔒-security--privacy)
- [📂 Repository Structure](#📂-repository-structure)
- [🚀 Getting Started (Build from Source)](#🚀-getting-started-build-from-source)
- [👥 Team Members & Contributions](#👥-team-members--contributions)
- [🎓 Academic & Institutional Details](#🎓-academic--institutional-details)
- [⚠️ Disclaimer](#⚠️-disclaimer)

---

## 📲 Download & Try the App

| Requirement | Details |
| :--- | :--- |
| **Direct APK Installer** | [**Download GNIOT First Aid APK from Google Drive**](https://drive.google.com) *(Replace with your Drive link)* |
| **Minimum OS** | Android 7.0 (Nougat / API 24) or higher |
| **Installation Note** | Enable **"Install from Unknown Sources"** on your Android device when prompted to install the prototype APK. |

> **📱 Quick Scan:** Scan the QR code inside the repository or app's **Founders & QR Direct Download Hub** to share the installer across campus devices instantly.

---

## ✨ Key Features

The application is organized into **four core tabs** (`Dashboard`, `First Aid`, `Campus Clinic`, `Medical ID`) alongside quick-access utility hubs:

### 1. 🚨 Dashboard (1-Tap Emergency SOS & Dispatch)
- **One-Tap Calling:** Direct **Call 112 SOS** (plus a persistent floating `112 SOS` button) and **Call Ambulance** dispatch.
- **Emergency Quick-Triggers:** Dedicated categories for *Medical Emergency*, *Cardiac / Chest Pain*, *Severe Trauma / Bleeding*, *Allergic Anaphylaxis*, and *Campus Lab Incident*.
- **Real-Time GPS SOS Beacon:** Syncs live user coordinates to Cloud Firestore for first responders.
- **Nearby Hospital & Ambulance Directory:** Displays distance/ETA estimates, ER desk numbers, and direct ambulance dial buttons:
  - **Govt. Institute of Medical Sciences (GIMS):** `108` / `+91 120 234 1738`
  - **Fortis Hospital Greater Noida:** `+91 120 430 0280` / `+91 120 430 0222`
  - **Yatharth Super Speciality Hospital:** `+91 95828 33333` / `+91 88004 47777`
  - **GNIOT Campus Medical & First-Aid Center:** `+91 120 232 8215` / `+91 120 232 8214`

### 2. 🩹 First Aid & Dr. GNIOT AI Doctor Assistant
- **Seven Offline Life-Saving Protocols:** Step-by-step illustrated checklists aligned with **AHA / Red Cross** standards (*Cardiac Arrest [CPR & AED]*, *Severe Bleeding Control*, *Choking*, *Burns*, etc.) stored locally in a **Room** database for zero-network reliability.
- **AI Doctor Assistant (`Dr. GNIOT Advanced AI`):** Powered by the **Gemini API** to deliver multi-specialty triage guidance (*Emergency & CPR Triage*, *Differential Symptom Analyzer*, *Blinkit Rx & Dosage Guide*, *GNIOT Doctor Matcher*) tailored to the patient's **AVPU** state (*Alert, Verbal, Pain, Unresponsive*).

### 3. 🏥 Campus Clinic & Blinkit Pharmacy
- **Doctor Appointment Booking:** Schedule and track visits with GNIOT Campus Clinic physicians (e.g., *Dr. Ananya Verma, Block B - Room 101*) across *General Medicine*, *Sports & Ortho*, *Mental Wellness*, *Dental & ENT*, and *Emergency Triage*.
- **1-Click Blinkit Medicine Links:** Direct integration with **Blinkit Pharma** (*GNIOT Gate 1 & Hostels*) for rapid delivery of essentials including *Paracetamol 650mg (Dolo)*, *ORS Electrolyte Pack*, *Cetirizine 10mg*, *Betadine Antiseptic + Gauze*, and *Burnol / Silverex Cream*.

### 4. 🪪 Encrypted Responder Medical ID
- **Zero-Friction Triage Info:** Keeps critical emergency data (**Blood Group** and **Known Allergies**) visible to first responders while locking sensitive medical history, medications, and clinical notes behind **`BiometricPrompt`** (fingerprint / face unlock).
- **Responder Break-Glass Access:** Enables emergency responder access with mandatory audit logging.

### 5. 🎨 Accessibility Themes & QR Distribution Hub
- Supports **Light**, **Dark**, and **High-Contrast** themes for readability under high-stress conditions.
- Built-in **Founders & QR Direct Download Hub** with a scannable QR code and shareable link for instant peer-to-peer distribution.

---

## 🏗️ System Architecture

The application follows a clean, layered **MVVM + Repository** architecture to ensure offline resilience and separation of concerns:

```mermaid
graph TD
    UI["UI Layer<br/>(Jetpack Compose & Material 3)"] --> VM["ViewModel<br/>(Screen State & User Actions)"]
    VM --> REPO["Repository<br/>(Single Source of Truth Layer)"]
    REPO --> ROOM["Room Database<br/>(Offline Protocols & Records)"]
    REPO --> FB["Firebase<br/>(Auth & Cloud Firestore)"]
    REPO --> GEMINI["Gemini API<br/>(Dr. GNIOT AI Triage)"]
    REPO --> ANDROID["Android Services<br/>(GPS, Keystore, Biometrics, Dialer)"]
```

---

## 🛠️ Data Storage & Tech Stack

### Technology Stack

| Technology | Role in the Project |
| :--- | :--- |
| **Kotlin** | Primary programming language |
| **Jetpack Compose & Material 3** | Declarative UI, Compose Navigation, and Light / Dark / High-Contrast themes |
| **Room Database** | Local on-device storage for offline first-aid protocols, hospital directory, and health records |
| **Firebase Authentication** | Sign-in with Google via Android Credential Manager |
| **Cloud Firestore** | Cloud storage for appointments, medical profiles, encrypted health records, and live GPS SOS beacons |
| **Android Keystore & BiometricPrompt** | Hardware-backed AES-256-GCM encryption and fingerprint / face unlock |
| **Gemini API (`Gemini 3.5 Flash`)** | Large language model powering the AI Doctor Assistant |
| **Target Compatibility** | Android 7.0 (API 24) and above |

### Storage Breakdown

| Data Type | Storage Location | Purpose |
| :--- | :--- | :--- |
| **First-Aid Content** | Local Room Database | Offline life-saving protocols & nearby hospital directory |
| **Health Records** | Cloud Firestore & Room | Personal medical details encrypted with AES-256-GCM |
| **Medical Profile** | Cloud Firestore | Blood group, allergies, and medications for Medical ID |
| **Appointments** | Cloud Firestore | Booking and tracking of campus clinic visits |
| **Location Beacons** | Cloud Firestore | Real-time GPS coordinates shared during an active SOS |

---

## 🔒 Security & Privacy

- **AES-256-GCM Hardware Encryption:** Sensitive health records and Medical ID fields are encrypted using a hardware-backed key managed by the **Android Keystore**.
- **Biometric & Break-Glass Access:** Locked records require fingerprint or facial authentication via `BiometricPrompt`, while emergency responder break-glass access is logged for accountability.
- **GDPR Article 17 Compliance:** Users can permanently delete their stored health records on request (*Right to Erasure*).
- **Secret Management:** API keys (`GEMINI_API_KEY`) are excluded from version control and injected securely via local build secrets.

---

## 📂 Repository Structure

```text
OFFLINE-CAMPUS-FIRST-AID-ASSISTANT/
├── app/                          # Android application source code (Kotlin, Jetpack Compose, Room, Firebase)
├── docs/                         # Project documentation & deliverables
│   └── Project_Report_GNIOT_First_Aid.pdf
├── gradle/                       # Gradle wrapper & dependency configurations
├── .gitignore                    # Excludes local.properties, API keys, and build artifacts
└── README.md                     # Project overview, APK download link, setup guide, and team credits
```

---

## 🚀 Getting Started (Build from Source)

### Prerequisites
- **Android Studio** (Ladybug or newer recommended)
- **JDK 17+**
- Physical Android device or emulator running **Android 7.0 (API 24)+**
- A **Firebase project** configured with Google Sign-In & Cloud Firestore
- A valid **Gemini API Key**

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/creature3674/OFFLINE-CAMPUS-FIRST-AID-ASSISTANT.git](https://github.com/creature3674/OFFLINE-CAMPUS-FIRST-AID-ASSISTANT.git)
   cd OFFLINE-CAMPUS-FIRST-AID-ASSISTANT
   ```

2. **Add Firebase Configuration:**
   - Download `google-services.json` from your Firebase Console and place it inside the `app/` directory.

3. **Configure Gemini API Key:**
   - Open or create `local.properties` in the root directory and add your key *(ensure `local.properties` is listed in `.gitignore`)*:
     ```properties
     GEMINI_API_KEY=your_gemini_api_key_here
     ```

4. **Build and Run:**
   - Open the project folder in **Android Studio**, sync Gradle, and deploy to a physical Android device *(recommended to test real phone dialing, GPS telemetry, and biometric unlock)*.

---

## 👥 Team Members & Contributions

Developed by **B.Tech CSE (1st Year) — Section B2** students at GNIOT *(Project Duration: 07 September 2026 – 21 November 2026)*:

| S. No. | Student Name | Roll No. | Student ID | Section | Role & Key Contributions |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | **Zaid** | `62` | `2601968` | B2 | **Lead Founder & AI Medical Lead** — AI Doctor Assistant, Gemini triage, and cloud sync |
| **2** | **Rahul Raj** | `42` | `2601420` | B2 | **Co-Founder & Emergency Systems Architect** — SOS dispatch, campus architecture, and core navigation |
| **3** | **Roshni Kumari** | `46` | `2601532` | B2 | **Co-Founder & Clinical First-Aid Protocol Director** — Step-by-step instructions and CPR/AED guides |
| **4** | **Pragati Singh** | `36` | `2602001` | B2 | **Co-Founder & Biometric Security Lead** — Biometric security and AES-256-GCM encrypted Medical ID |
| **5** | **Manish Raj** | `29` | `2602332` | B2 | **Co-Founder & GPS Telemetry & Ambulance Lead** — Real-time GPS tracking and one-tap ambulance network |
| **6** | **Yash Kumar** | `09` | `2601440` | B2 | **Co-Founder & Campus Clinic & Pharmacy Lead** — Campus clinic appointments, Blinkit medicine links, and QR distribution |

---

## 🎓 Academic & Institutional Details

| Field | Details |
| :--- | :--- |
| **Project Title** | Offline Campus First-Aid Assistant (`GNIOT First Aid`) |
| **Lab / Subject Code** | Innovation & Design Thinking Lab (`AID 151`) |
| **Department** | Department of Applied Sciences / CSE (1st Year) |
| **Course & Batch** | B.Tech — Computer Science & Engineering (Section B2, Batch 2026–2030) |
| **Project Duration** | 07 September 2026 – 21 November 2026 *(Report Date: 23 November 2026)* |
| **Project Guide** | **Ms. Vivekta Singh** *(Assistant Professor, CSE 1st Year)* |
| **Dean of 1st Year** | **Dr. B.S. Chauhan** |
| **Institute** | Greater Noida Institute of Technology (Engg. Institute), Plot No. 7, Knowledge Park-II, Greater Noida, Gautam Buddh Nagar, Uttar Pradesh – 201310 |
| **University Affiliation** | Dr. A.P.J. Abdul Kalam Technical University (AKTU), Lucknow *(Approved by AICTE, Delhi)* |

---

## ⚠️ Disclaimer

> **GNIOT First Aid** is an academic prototype built for educational and campus emergency-preparedness support. It is **not** a medical diagnostic tool and cannot replace professional medical assessment or emergency services. The AI Doctor Assistant provides general triage guidance only and may produce incomplete information. **In any critical emergency, immediately dial `112` or contact professional medical responders.**
