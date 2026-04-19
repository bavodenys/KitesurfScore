# Project Brief: KiteScore (Personalized Session Predictor)

## 1. Executive Summary
KiteScore is a specialized mobile application for kitesurfing, wingsurfing, and windsurfing. Unlike generic weather apps, KiteScore translates raw forecast data into a **Personalized Session Probability Score (0–100)**. The goal is to tell the user not just what the wind is doing, but whether *they* specifically should go to the beach based on their gear, weight, and skill level.

## 2. The Core Problem
*   **Data Overload:** Current apps (Windy, Windfinder) provide raw data that requires manual interpretation.
*   **The "Should I Go?" Dilemma:** Riders often drive to the beach only to find the wind is too light for their specific gear or the tide is wrong for that spot.
*   **Static Forecasts:** Global weather models often miss local thermal effects or "micro-climates" known only to locals.

## 3. The "Session Score" Logic (0-100)
The app calculates a score based on a weighted algorithm:

*   **Wind Quality (50%):** Speed, gust consistency, and direction relative to the spot (onshore vs. offshore).
*   **Personal Gear Match (30%):** Cross-referencing the wind speed with the user's "Quiver" (kite/wing sizes) and body weight.
*   **Environment (20%):** Tide windows (e.g., "this spot only works at low tide"), wave period, and water temperature.

## 4. Key Features & User Motivation
To solve the "Cold Start" problem and gather data for Machine Learning, the app includes several "stickiness" features:

### A. Effortless Logging (The Data Source)
*   **Geofenced Triggers:** Detection when a user is at a spot, triggering a "One-Tap Log" notification after they leave.
*   **The Gear Odometer:** Tracks hours used on specific kites/boards. This provides immediate value to the user for maintenance and resale value.

### B. Gamification (The Social Hook)
*   **Local Legend:** A Strava-style ranking for the person with the most sessions at a specific spot.
*   **Spot Karma:** Users who contribute live reports (e.g., "It's pumping!") gain access to premium data (e.g., crowd density).

### C. Smart Notifications
*   **The "Go Now" Alert:** A push notification when the personalized score for a "Favorite Spot" hits a user-defined threshold (e.g., >85).

## 5. Machine Learning Roadmap
The app follows a three-stage data evolution:
1.  **Heuristic Phase:** Uses a manual physics-based formula (Wind + Weight + Kite Size).
2.  **Feedback Phase:** Users rate their session accuracy (e.g., "The app said 70, but it was a 90").
3.  **ML Phase:** The algorithm learns local anomalies (e.g., "When the forecast says 12 knots NE, this spot actually delivers 18 knots").

## 6. Target User Profile
*   **The Weekend Warrior:** Limited time; needs to know if the 1-hour drive is worth it.
*   **The Beginner:** Needs guidance on which kite size to pump up safely.
*   **The Pro:** Wants to track gear wear and tear and defend "Local Legend" status.

## 7. Technical Requirements for Future AI
*   **Integration:** OpenWeatherMap API, Windy API, or similar.
*   **Database:** Needs to store User Profiles (Weight, Skill), Gear Quivers, Spot Geospatial data, and Session Logs.
*   **Platform:** iOS and Android (Flutter or React Native preferred).