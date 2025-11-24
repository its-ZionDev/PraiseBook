# PraiseBook – Unified Product Requirements Document (PRD)

This document unifies the **original full PRD** and the **implementation plan** into a single, authoritative reference for Cursor and development.

---

## 1. Overview

**App Name:** *PraiseBook*

PraiseBook is an Android mobile application designed to modernize the worship experience by offering a digital songbook enriched with Scripture, prayer guidance, personal notes, and user personalization. Built with Kotlin and Supabase, it ensures a synced and accessible devotional tool for church members, musicians, and worship leaders.

PraiseBook improves readability, accessibility, and engagement through clean UI, offline support, daily devotionals, and real-time data features like trending songs.

---

## 2. Essential Core Features

### Authentication

* Email/password login and registration
* Google OAuth via Supabase Auth
* Secure user document auto‑creation
* Password reset workflow
* Persistent sessions

### Home Dashboard

* Daily Scripture verse
* Daily encouraging prayer
* Trending songs (Top 5 with like counts)
* Universal search bar (songs by title or serial number)
* Quick navigation shortcuts

### Song Management

* Complete worship song database
* Song details: title, serial number, lyrics
* Like/unlike functionality
* Share lyrics externally
* Adjustable font size
* Offline content support
* Song categories + filtering and sorting
* Suggested songs section

### Personal Notes System

* Create, edit, delete notes
* Title + rich description
* Auto-save
* Search by title
* Pinning and optional tags
* Card previews of notes

### Prayer Resources

* Categorized prayer cards
* Expandable prayer details
* Related Bible verses
* Mark prayers as favorites
* Search + category filter

### Settings & Personalization

* Update display name and profile picture
* Theme options: Light, Dark, System Default
* Global font size preferences
* Offline storage management
* Profile, About, Help
* Logout

### Offline Functionality

* Downloadable songs and prayers
* Local caching via Room
* Auto-sync when online

---

## 3. Tech Stack

### Front-End (Android Native)

* **Language:** Kotlin
* **UI:** Jetpack Compose (preferred)
* **State Management:** ViewModel + Kotlin Flows
* **Navigation:** Jetpack Navigation Component
* **Offline:** Room Database + DataStore
* **IDE:** Android Studio
* **Dependency Management:** Gradle

### Back-End (Supabase)

* Supabase Auth (Email + Google)
* Supabase Postgres
* Supabase Storage (profile images)
* Supabase Edge Functions (optional automation)
* REST + Real-time APIs

### External Integrations

* Daily Bible verse API
* Android share sheet
* Firebase Cloud Messaging

---

## 4. Design Preferences

### Visual Style

A devotional, calm, and minimal aesthetic supporting worship environments.

### Colors

* Deep Navy (#1B365D)
* Warm Gold (#D4AF37)
* Soft Sage (#87A96B)
* White (#FFFFFF)
* Dark Mode: Charcoal (#2C3E50)

### Typography

* Headings: Playfair Display
* Body: Inter
* Scripture: Crimson Text

### UI Guidelines

* High readability
* Simple, clean card layouts
* Smooth transitions
* Consistent iconography
* Fully responsive for all Android devices

---

## 5. Screens & Pages

### Authentication

* Login
* Register
* Forgot Password

### Main App Screens

**Home** – Verse, daily prayer, trending songs, search bar

**Songs List** – Search, filters, categories, like counts

**Song Detail** – Lyrics, font size, like/share, offline toggle

**Notes** – List + search

**Note Editor** – Title + editor + auto-save

**Prayers** – Categories, search, expandable cards

**Prayer Detail** – Full text, related verses, favorite

**Settings** – Profile, theme, font size, offline management

**Profile Edit** – Avatar & name

**Offline Content** – Manage downloaded items

**Favorites** – Saved songs and prayers

**Search Results** – Mixed content

---

## 6. Navigation Structure

### Bottom Navigation Tabs

* Home
* Songs
* Notes
* Prayers
* More

### Secondary Navigation

* Profile menu
* Search icon
* Floating action buttons

**Hierarchy:** Home → Songs → Song Detail → Back

---

## 7. User Flow

### Initial

Launch → Authentication → Home screen loads

### Daily Use

* Read scripture + prayer
* Search/open songs
* Take sermon notes
* Browse prayers
* Use offline items

### Interaction

* Liking songs affects trending
* Sharing through Android share sheet

### Offline

* Downloads → offline use → sync on reconnect

---

# 8. Implementation Plan

This section is specifically designed for Cursor. It breaks down how the project should be built.

## Phase 1 – Project Setup

* Create Android Studio project (Kotlin + Compose)
* Add core dependencies: Compose BOM, Navigation, ViewModel, Kotlin Coroutines, DataStore, Room
* Integrate Supabase SDK
* Initialize folder structure (`ui`, `viewmodel`, `repository`, `data`, `network`, `model`)
* Implement theme system (Light/Dark/System)

## Phase 2 – Authentication

* Supabase Auth integration
* Screens: Login, Register, Forgot Password
* ViewModels for form validation & auth state
* Persist session
* Redirect authenticated users to Home

## Phase 3 – Home Dashboard

* Build Verse of the Day component (API or DB)
* Daily prayer component
* Trending songs (real-time like count)
* Search bar + navigation
* UI animations & card layout

## Phase 4 – Songs Module

1. Data modelling in Supabase
2. Local Room cache
3. Songs list screen with search, filters, categories
4. Song detail: lyrics, like/unlike, share, offline toggle
5. Sync offline items
6. Suggested songs component

## Phase 5 – Notes Module

* Local notes table in Room
* Notes list view + search
* Rich editor screen
* Auto-save
* Pinning/tagging system

## Phase 6 – Prayers Module

* DB structure for prayers
* Categories + search
* Expandable prayer cards
* Prayer detail view
* Favorite toggle

## Phase 7 – Settings Module

* Profile edit (image upload to Supabase Storage)
* Font size settings
* Theme selector
* Manage offline downloads
* App info & logout

## Phase 8 – Offline Mode

* Room caching for songs + prayers
* DataStore for preferences
* Sync system for re-connect events

## Phase 9 – Final Polish & Deployment

* Accessibility pass
* Performance optimization
* Firebase notifications (optional)
* Build release version
* Prepare Play Store listing

---

# 9. Database Schema (Supabase)

### `users`

* id (pk)
* email
* display_name
* avatar_url
* created_at

### `songs`

* id (pk)
* serial_number
* title
* lyrics
* category
* likes_count
* created_at

### `user_likes`

* id (pk)
* user_id (fk)
* song_id (fk)

### `prayers`

* id (pk)
* title
* category
* content
* verses
* created_at

### `notes`

* id (pk)
* user_id (fk)
* title
* content
* pinned (bool)
* created_at
* updated_at

---

# 10. Development Notes for Cursor

* Always follow MVVM
* All API calls should be wrapped in repositories
* Use Flow for UI state exposure
* Provide sealed UI states: Loading, Success, Error
* Store tokens using DataStore
* Room for local offline items