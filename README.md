# Expense Management Application

## Overview

This is a simple Expense Management Application built using Android (Kotlin) and Jetpack Compose.  

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose
- **Architecture:** MVVM (Model-View-ViewModel)
- **Database:** Room (SQLite abstraction)
- **Asynchronous Handling:** Kotlin Coroutines & Flow

## Features Implemented

- Add new expenses (title + amount)
- Delete expenses
- View list of expenses
- Automatically calculated total expense amount
- Local data persistence using Room Database


## Architecture & Design Decisions

### 1. MVVM Architecture
I chose MVVM to:
- Separate UI and business logic
- Improve maintainability
- Make the code testable and scalable

### 2. Room Database
Room was selected because:
- It provides an abstraction layer over SQLite
- Ensures compile-time SQL verification
- Supports Flow for reactive updates

### 3. Flow for Reactive Updates
Flow is used to:
- Automatically observe database changes
- Update UI when data changes
- Avoid manual refresh logic

### 4. Coroutines
Coroutines are used to:
- Perform database operations off the main thread
- Prevent UI blocking
- Handle asynchronous tasks efficiently


## Assumptions Made

- Expenses only require title and amount
- No authentication is needed
- Data is stored locally (no cloud sync)


## Trade-offs

- No advanced filtering or category management added to keep the scope focused.
- No remote backend integration.
- Basic UI design prioritizing functionality over visual polish.

## Possible Improvements (Future Scope)

- Add expense categories
- Add date selection
- Monthly/weekly analytics
- Export data as CSV
- Add unit tests
- Improve UI design and animations


## How to Run the Project

1. Clone the repository
2. Open in Android Studio
3. Sync Gradle
4. Run on emulator or physical device


[Your Name]

