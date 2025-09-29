# Dhaka ParkEase - Project Flow Design Document

This document outlines the project flow and design for Dhaka ParkEase, a mobile application to help users find and book parking spots in Dhaka.


#EditbyFairuzAnikaAuthoi

## 1. Team and Title Details

*   **Project Title:** Dhaka ParkEase
*   **Team Members:**
    *   Fairuz Anika Authoi
    *   Raiyan Alif
    *   Subhana Shakil
    *   Taufik Islam
    *   Murad jahan
    *   Md Naiem



## 2. Overview of the project

*   **Story:** Finding safe and available parking in Dhaka is a major challenge for drivers, leading to wasted time, fuel, and frustration. Dhaka ParkEase is a mobile application designed to solve this by providing a real-time map of available parking spots, allowing users to book and pay for them seamlessly.
*   **Target Platform:** Android and iOS smartphones.
*   **Visual Style:** A clean, modern, and map-centric user interface. The design will prioritize clarity and ease of use, with a simple color palette: green for available spots, red for occupied, and a calming blue for the main brand color.
*   **Audio Style:** Minimalist. Sound will only be used for essential notifications, such as a successful booking confirmation or a warning when parking time is about to expire.



## 3. Project flow screens and flow

The user journey is designed to be simple and intuitive. The primary flow involves finding a spot, booking it, and managing the session.

**Main User Flow:**
1.  **Splash Screen:** App logo displayed on launch.
2.  **Login/Signup Screen:** User enters credentials or creates a new account.
++++++3.  **Main Map View:** The core screen. Displays a map with color-coded pins for parking locations. Users can see their current location.
4.  **Spot Details Screen:** Tapping a pin on the map opens this screen, showing the spot's address, hourly rate, and photos.
5.  **Booking Screen:** User selects the duration and confirms the booking.
6.  **Payment Gateway:** User enters payment information to complete the transaction.
7.  **Active Session Screen:** Displays a countdown timer for the current parking session.
8.  **User Profile:** Accessible from the Main Map, shows booking history and account settings.

**Screen Flow Diagram:**

*This is where you would add your image. A text-based example is below.*

`[App Launch]` -> `[Splash Screen]` -> `[Login Screen]` -> `[Main Map View]`
*   From `Main Map View`, user can tap a pin -> `[Spot Details Screen]`
*   From `Spot Details Screen`, user clicks "Book Now" -> `[Booking Screen]`
*   From `Booking Screen`, user confirms -> `[Payment Gateway]`
*   After successful payment -> `[Active Session Screen]`
*   From `Main Map View`, user can also tap profile icon -> `[User Profile]`

![Screen Flow Diagram for Dhaka ParkEase](screenflow.png)
*(Note: You will need to create and upload an image named `screenflow.png` for this link to work.)*

---

## 4. User Interface

Details for a few key screens are noted below.

*   **Main Map View:**
    *   **Description:** A full-screen map interface (like Google Maps). A search bar is at the top. A user profile icon is in the top-right corner. Green and red pins are scattered across the map indicating parking availability.
    *   **Visual Changes:** When a user taps a pin, a small information card slides up from the bottom of the screen with the location's name and price.
    *   **Sounds:** None.

*   **Active Session Screen:**
    *   **Description:** This screen is dominated by a large, clear digital countdown timer showing the remaining parking time. Below the timer, it shows the parking location and the user's vehicle number. There are two main buttons: "Extend Time" and "End Session".
    *   **Visual Changes:** The timer's color will change from green to yellow when there are 10 minutes left, and to red for the last 2 minutes.
    *   **Sounds:** A short, pleasant notification chime will play when the session is successfully started. A more urgent, but not alarming, notification sound will play when the timer hits the 10-minute mark.

---

## 5. Usage

This section describes the mechanics behind key user actions.

*   **User Login Process:**
    *   **Action:** The user enters their registered phone number and password and taps "Login".
    *   **Mechanics:** The app sends these credentials to the backend server for verification.
    *   **Result (Success):** If the credentials are valid, the server returns a success token. The app saves this token and navigates the user to the `Main Map View`.
    *   **Result (Failure):** If credentials are invalid, the server returns an error. The app displays a message like "Invalid phone number or password."

*   **Booking a Parking Spot:**
    *   **Action:** From the `Spot Details Screen`, the user taps "Book Now", selects a duration (e.g., 2 hours), and confirms payment.
    *   **Mechanics:** The app sends a booking request to the server. The server temporarily reserves the spot and initiates a payment transaction.
    *   **Result (Success):** If payment is successful, the server updates the parking spot's status in the database from "available" to "occupied". The app receives a confirmation and transitions the user to the `Active Session Screen`.
    *   **Needed:** Real-time database to manage spot status, a payment gateway integration (like bKash or Nagad).

---

## 6. Assets

This is a list of the required visual and audio assets for the project.

*   **Images & Icons:**
    *   App Logo (for splash screen and app icon)
    *   Map Pin - Available (Green color)
    *   Map Pin - Occupied (Red color)
    *   User Profile Icon
    *   Car Icon
    *   Clock/Timer Icon
    *   Back Arrow Icon
    *   Search Icon

*   **Sounds:**
    *   `notification_success.mp3`: A short, positive sound for successful bookings.
    *   `notification_warning.mp3`: A gentle alert sound for when parking time is running low.
    *   `notification_error.mp3`: A subtle sound for failed actions (e.g., payment failure).
# Team Coding Standards and Workflow

Welcome to our team's official guide for writing clean, consistent, and maintainable code. Adhering to these standards is crucial for efficient collaboration and building high-quality software.

This document is divided into three main sections:
1.  [Universal Principles](#1-universal-principles)
2.  [Automation: Enforcing the Standards](#2-automation-enforcing-the-standards)
3.  [Workflow and Collaboration Standards](#3-workflow-and-collaboration-standards)

---

## 1. Universal Principles

These are the core philosophies our team agrees on. They form the foundation of our coding practices.

### Naming Conventions

Clear and consistent naming is critical for readability.

*   **Be Descriptive**: Names should reveal intent.
    *   **Bad:** `calcTime()`
    *   **Good:** `calculateParkingDuration()`
    *   **Bad:** `flag`
    *   **Good:** `userHasActiveBooking`

*   **Be Consistent**: We adhere to the following casing conventions.
    *   `PascalCase` for Classes (e.g., `ParkingLot`, `UserVehicle`)
    *   `camelCase` for variables and functions (e.g., `findAvailableSpot`, `userName`)
    *   `SCREAMING_SNAKE_CASE` for constants (e.g., `MAX_PARKING_CAPACITY`, `API_KEY`)

*   **Language**: Use **English** for all variable names, function names, and comments. This is the global industry standard.

### Comments and Documentation

*   **Explain "Why," Not "What"**: Good code should be self-documenting. Comments are reserved for explaining *why* a complex or non-obvious decision was made, not to repeat what the code is doing.
    *   **Bad:**
        ```javascript
        // increment count by 1
        count++;
        ```
    *   **Good:**
        ```javascript
        // We add a 5-minute buffer to allow users to gracefully exit the garage.
        exitTime.addMinutes(5);
        ```

*   **Function/Method Headers**: Every major function or API endpoint should have a comment block explaining its purpose, parameters, and return value.
    ```javascript
    /**
     * Calculates the total parking fee for a given vehicle.
     * @param {Date} entryTime - The timestamp when the vehicle entered.
     * @param {Date} exitTime - The timestamp when the vehicle exited.
     * @returns {number} The total calculated parking fee.
     */
    function calculateParkingFee(entryTime, exitTime) {
      // ... implementation
    }
    ```

### Core Philosophies

*   **DRY (Don't Repeat Yourself)**: If you find the same block of code in multiple places, abstract it into a reusable function or shared component. Duplication is a primary source of maintenance nightmares.

*   **KISS (Keep It Simple, Stupid)**: Favor simple, readable code over clever, complex one-liners. Always write code for the next developer who will read it (which might be you in three months).

### File Organization

We group files by **feature** to keep related code together and improve modularity.
