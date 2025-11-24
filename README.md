# PraiseBook

PraiseBook is a modern Android worship companion app that brings together digital songbook features, daily devotionals, prayer resources, and personal spiritual notes. Built using Jetpack Compose and powered by Supabase, it provides a seamless, mobile-first experience for church members, worship teams, and individuals seeking a structured devotional journey.

---

## 🌟 Features

### **Worship Songbook**
- Full lyrics for all church songs
- Search by song name or serial number
- Like and share songs
- Trending songs based on likes
- Adjustable font size for readability
- Offline support for downloaded songs
- Song categories and filtering

### **Daily Devotion Hub**
- Verse of the Day
- Short daily prayer
- Trending worship searches
- Quick access to songs, notes, and prayer sections

### **Personal Notes**
- Create, edit, and delete notes
- Title + rich text content
- Search notes by title
- Pinning and optional tagging
- Auto-save and timestamp tracking

### **Prayer Library**
- Categorized prayer topics
- Expandable prayer cards
- Scripture-supported prayers
- Favoriting prayers for quick access
- Offline access for downloaded content

### **User Profiles & Settings**
- Email and Google authentication via Supabase
- Profile editing (name & avatar)
- Light, dark, and system themes
- Font size preferences app-wide
- Manage offline downloads
- Logout and account options

---

## 🛠️ Tech Stack

### **Front-End (Android)**
- Kotlin
- Jetpack Compose
- ViewModel + Kotlin Flows
- Navigation Component
- Room Database & DataStore
- Material 3 + Android Jetpack libraries

### **Back-End (Supabase)**
- Postgres database
- Supabase Auth (email + Google)
- Supabase Storage (profile images)
- Real-time features for likes/trending
- REST + optional Edge Functions

### **Other Integrations**
- Bible API for daily verses
- Firebase Cloud Messaging (optional)
- Native Android Share Sheet

---

## 📁 Project Structure (High-Level)
app/
├─ data/
├─ domain/
├─ ui/
├─ network/
└─ utils/
docs/
└─ songbook-prd.md

---

## 🚀 Getting Started

### **Prerequisites**
- Android Studio (latest stable)
- Kotlin compiler
- Supabase project with:
  - Auth enabled
  - Database tables set up
  - Storage bucket for user images

### **Clone the Repository**
```bash
git clone https://github.com/<your-username>/praisebook.git
cd praisebook
```

## Open in Android Studio
- Open the project folder
- Sync Gradle
- Add your Supabase API keys and base URL

## 📄 License
- This project is released under the MIT License.

## 🙏 Purpose
- PraiseBook aims to bring simplicity and spiritual focus to worship gatherings and personal devotion. By combining technology with faith-driven content, it serves as a reliable companion for worshippers anytime, anywhere.

