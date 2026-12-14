BookWorm 📚🐛

A sleek iOS reading tracker and book review application built with SwiftUI and SwiftData to log, rate, and reflect on your reading journey.

📱 About The Project

BookWorm is a personal library and reading log app designed for book lovers who want to keep track of every title they read. Users can add new books with author details, genres, star ratings, personal reviews, and completion dates—all automatically persisted on-device using Apple's modern SwiftData framework.

This project highlights key modern iOS development concepts, including @Model schema definitions, @Query sorting and live updates, custom reusable UI components (like an interactive 5-star rating view), form validation, and swipe-to-delete list management.

🛠️ Built With

SwiftUI — Declarative UI framework used for building lists, modal sheets, detail views, and custom rating components.

SwiftData — Modern persistence framework powering local database storage (@Model, @Query, and ModelContext).

Swift — Core application logic, date formatting, and validation rules.

Xcode / iOS SDK — Development, SwiftUI Previews, and iOS Simulator testing environment.

✨ Features

Personal Reading Library: View all logged books in a clean, organized list with genre badges, ratings, and quick navigation to full details.

Add & Validate Books: Dedicated modal sheet (AddBookView) to record book titles, authors, genres (Fantasy, Horror, Kids, Mystery, Poetry, Romance, Thriller), star ratings, and written thoughts.

Custom Star Rating Component: Reusable, interactive 5-star rating control (RatingView) supporting both interactive selection and read-only display.

Detailed Book View & Date Tracking: Inspect full book reviews alongside genre-themed header artwork and formatted date stamps (Date.now) showing when each book was added.

Swipe-to-Delete & Confirmation Alerts: Easily remove entries with swipe gestures or an in-view delete button protected by a confirmation alert.


📂 Project Structure

BookWorm/
├── BookWormApp.swift       # App entry point configured with .modelContainer(for: Book.self)
├── Book.swift              # SwiftData @Model class representing a saved book
├── ContentView.swift       # Main book list with @Query sorting, navigation, and deletion
├── AddBookView.swift       # Modal form for adding new books and reviews
├── DetailView.swift        # Full book detail screen with genre banner, review, and delete alert
├── RatingView.swift        # Reusable interactive 5-star rating component
├── EmojiRatingView.swift   # Visual emoji indicator mapped to 1–5 star ratings
└── Assets.xcassets         # Genre header images, app icons, and accent colors
