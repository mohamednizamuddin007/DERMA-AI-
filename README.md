# 🩺 DermaAI

### AI-Powered Skin Health Monitoring & Dermatology Assistance Platform

DermaAI is a full-stack skin health platform designed to help users identify potential skin conditions, understand their symptoms, monitor their skin health over time, and connect with nearby dermatologists for professional care.

Built with accessibility and healthcare awareness in mind, DermaAI combines intelligent skin assessment, specialist discovery, environmental insights, and multilingual support into a single user-friendly platform.

## 🚨 Problem Statement

Skin diseases are among the most commonly ignored health issues, especially among workers who are regularly exposed to harsh environments.

The inspiration behind DermaAI came from observing the challenges faced by firecracker industry workers and other laborers who work daily in environments exposed to chemicals, heat, smoke, dust, and skin irritants. Despite being at higher risk of developing skin-related conditions, many continue working without seeking medical attention due to financial constraints, limited access to specialists, lack of awareness, or demanding work schedules.

In many cases, people are unable to determine:

* Whether a skin condition is serious
* When professional medical care is needed
* Which specialist to consult
* How their condition is progressing over time

As a result, conditions that could have been treated early are often ignored until they become severe.

This creates a gap between early symptom detection and timely medical treatment.

## 💡 Solution

DermaAI bridges this gap by providing an accessible digital healthcare platform that supports users throughout their skin-health journey.

The platform allows users to:

* Upload images of affected skin areas
* Receive AI-assisted skin assessments
* Understand symptoms and preventive measures
* Consult an AI Health Advisor
* Monitor environmental factors affecting skin health
* Track previous reports and progress
* Find nearby dermatologists
* Schedule appointments for professional consultation

Rather than replacing medical professionals, DermaAI promotes early awareness and encourages timely medical intervention.

## ✨ Core Features

### 📸 AI Skin Analysis

* Upload images through camera or gallery
* AI-assisted skin condition assessment
* Condition descriptions and symptom analysis
* Severity indication and recommendations
* Home-care and preventive guidance

### 💬 AI Health Advisor

* Interactive healthcare assistant
* Answers skin-health related questions
* Explains reports in simple language
* Provides preventive care suggestions
* Supports English and Tamil conversations

### 🏥 Dermatologist Finder & Appointment Booking

* Discover nearby dermatologists
* View specialist details
* Book consultations
* Manage appointments
* Access healthcare facilities quickly

### 📊 Health History & Progress Tracking

* Store previous scan reports
* Maintain patient history
* Monitor changes over time
* Access historical records anytime

### 🌦 Environmental Health Dashboard

* UV Index monitoring
* Temperature tracking
* Humidity information
* Environmental skin-health alerts
* Personalized weather insights

### 🌐 Bilingual Accessibility

* English Support
* Tamil Support
* Localized healthcare experience

### 🔒 Secure User Management

* Secure Authentication
* Protected User Data
* Cloud-Based Storage
* Privacy-Focused Architecture

## 🛠 Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* Framer Motion
* React Router

### Backend

* Node.js
* Express.js

### Database & Cloud Services

* Firebase Firestore
* Firebase Authentication
* Firebase Storage

### AI & Intelligent Systems

* Computer Vision-Based Image Analysis
* AI-Powered Skin Assessment
* Conversational Health Assistant
* Automated Clinical Report Generation

### Localization

* i18next
* React-i18next



## 🎯 Target Users

* Firecracker Industry Workers
* Factory Employees
* Construction Workers
* Farmers
* Rural Communities
* Students
* Elderly Individuals
* General Public

## 🔮 Future Scope

* Mobile Application Development
* Telemedicine Integration
* Doctor Dashboard
* Treatment Progress Comparison
* Additional Regional Languages
* Digital Prescription Support
* Advanced Skin Disease Monitoring




## 🏗️ System Architecture

```
                                  +-------------------+
                                  |    React Client   |
                                  | (Tamil & English) |
                                  +---------+---------+
                                            |
         +----------------------------------+----------------------------------+
         |                                  |                                  |
+--------v---------+               +--------v---------+               +--------v---------+
|  Firebase Auth   |               |   Express API    |               | Firestore DB     |
| (Patient Login)  |               | (Server Layer)   |               | (Scan History &  |
+------------------+               +--------+---------+               |  Appointments)   |
                                            |                         +------------------+
                                   +--------v---------+
                                   | Google Gemini API|
                                   | (Vision & NLP)   |
                                   +------------------+
```

---
## ❤️ Vision

We believe healthcare support should be accessible to everyone, including workers and communities that are often overlooked.

DermaAI aims to promote early skin-health awareness, encourage timely medical consultation, and make dermatological care more accessible through technology.

Because every worker, every family, and every individual deserves the opportunity to recognize health concerns early and seek the care they need.
