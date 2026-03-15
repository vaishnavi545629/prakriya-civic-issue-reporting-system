# 📱 PRAKRIYA – Civic Issue Reporting & Management System

![Android](https://img.shields.io/badge/Platform-Android-green)
![Java](https://img.shields.io/badge/Language-Java-orange)
![Firebase](https://img.shields.io/badge/Backend-Firebase-yellow)
![Database](https://img.shields.io/badge/Database-Firestore-blue)
![Status](https://img.shields.io/badge/Project-Academic-blueviolet)

---

## 🏙️ Overview

PRAKRIYA is an Android application designed to improve civic engagement by allowing citizens to report and track public infrastructure issues in their locality.

The platform connects citizens, administrators, and municipal authorities through a structured digital workflow to ensure efficient issue reporting and resolution.

Citizens can report issues such as:

- Potholes  
- Broken streetlights  
- Garbage accumulation  
- Infrastructure damage  
- Local community issues  

The system is built using Java, XML, and Firebase Firestore, providing a lightweight and scalable solution for civic issue management.

---

## 🎯 Objective

Many traditional civic complaint systems suffer from:

- Slow response times  
- Lack of transparency  
- Poor communication between citizens and authorities  
- No centralized tracking system  

PRAKRIYA addresses these issues by introducing a location-based digital reporting system with role-based management and issue tracking.

---

## 🚀 Key Features

### Citizen Module

- Report civic issues with images  
- Automatic GPS-based location tagging  
- Select issue categories  
- Track complaint status  
- View previously submitted complaints  

### Admin Module

- Verify submitted issues  
- Validate reported locations  
- Detect duplicate complaints  
- Approve or reject reports before forwarding  

### Authority Module

- Receive verified complaints  
- Update issue resolution progress  
- Manage assigned civic problems  

---

## 🧠 Core Functional Concepts

### Location Verification

The system uses GPS coordinates extracted from uploaded images and compares them with the location entered by the user. This helps improve the authenticity of complaints and ensures accurate civic issue reporting.

---

### Duplicate Complaint Detection

To avoid repeated reports for the same issue, the system checks:

- Issue category  
- Geographic coordinates  
- Proximity between complaints  

This prevents redundant processing and improves administrative efficiency.

---

### Image Handling

Images are converted into Base64 encoded strings and stored directly in Firebase Firestore. They are decoded during retrieval when displayed in the application. This simplifies storage management and reduces infrastructure complexity.

---

## 🏗️ System Architecture

Android Application (Java + XML)

↓

Role-Based Access Control  
(User / Admin / Authority)

↓

Firebase Authentication

↓

Cloud Firestore Database

↓

Issue Verification & Management

↓

Issue Tracking and Resolution

---

## 🧑‍💻 Technology Stack

| Category | Technology |
|---------|-------------|
| Platform | Android |
| Programming Language | Java |
| UI Design | XML |
| Backend | Firebase Firestore |
| Authentication | Firebase Authentication |
| Location Services | Android GPS API |
| Image Processing | Base64 Encoding |
| IDE | Android Studio |

---

## 🔐 Role-Based Access

| Role | Permissions |
|-----|-------------|
| Citizen | Report and track issues |
| Admin | Validate and manage complaints |
| Authority | Resolve verified issues |

---

## 📊 Workflow

1. Citizen reports an issue with image and location  
2. GPS metadata is verified  
3. Admin reviews and validates the complaint  
4. Duplicate detection checks existing reports  
5. Verified issues are forwarded to authorities  
6. Authorities update the resolution status  
7. Citizens track progress in the application  

---

## 📱 Application Modules

- User Authentication  
- Issue Reporting  
- Image Processing  
- Location Validation  
- Admin Dashboard  
- Authority Dashboard  
- Issue Status Tracking  

---

## ⚙️ Installation

### Prerequisites

- Android Studio  
- Java JDK 8 or higher  
- Firebase Project  
- Android Device or Emulator  

### Setup Steps

1. Clone the repository
2. Open the project in Android Studio
3. Add Firebase configuration file inside:

app/google-services.json

4. Sync Gradle files
5. Run the application

---

## 🔥 Firebase Setup

Enable the following services:

- Firebase Authentication  
- Cloud Firestore Database  

Example Firestore collections:

users  
issues  
verified_issues  
resolution_updates  

---

## 🌍 Future Enhancements

- Push notification system  
- AI-based issue prioritization  
- Government API integration  
- Web admin dashboard  
- Multilingual support  
- Analytics and reporting system  

---

## 👩‍💻 Developer

Vaishnavi Kidav
