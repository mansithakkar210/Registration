# iOS Registration & Sign In Screens – UI Design

## Overview
This project contains **Registration and Sign In screen designs** built using **Swift, UIKit, and Storyboards**.  
The focus of this repository is on **UI layout, visual structure, and screen flow**, without implementing input validation, business logic, or backend integration.

---

## Screens Included

### 1) Registration Screen
The registration screen includes the following input fields:

- **Full Name**
- **Email Address**
- **Birthdate**
- **Phone Number**
- **Password**

A **Register / Sign Up** button is included to demonstrate the complete form layout.

---

### 2) Sign In Screen
The sign in screen includes:

- **Username**
- **Password**

A **Sign In** button is included to demonstrate login flow.

---

## UI Notes
- UI is implemented using **Storyboards**
- Standard UIKit components are used:
  - `UITextField` for text inputs
  - Secure text entry for password fields
  - Date input for birthdate
- Screens are designed for **visual demonstration only**
- No input validation or authentication logic is implemented

---

## Navigation
- Navigation is implemented using **UINavigationController**
- Storyboard segues demonstrate:
  - Sign In → Registration
  - Registration → Sign In

---

## Tech Stack
- **Language:** Swift
- **UI Framework:** UIKit
- **Layout:** Storyboards
- **Architecture:** MVC (UI-focused)

---

## Requirements
- Xcode 14+
- iOS 15+ (recommended)

---

## Setup & Run
1. Clone the repository:
   ```bash
   git clone <repository-url>
