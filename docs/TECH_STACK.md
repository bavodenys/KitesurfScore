# Tech Stack - KiteScore

## Frontend
- **Framework:** Flutter (Dart)
- **State Management:** Riverpod (for clean, testable state)
- **Maps:** Google Maps Flutter plugin
- **Local Storage:** Shared Preferences (for user settings)

## Backend & Database
- **Provider:** Supabase (PostgreSQL)
  - *Reason:* SQL is better than NoSQL for the complex data relationships and future Machine Learning analysis.
- **Authentication:** Supabase Auth (Email/Social)
- **Edge Functions:** Supabase Functions (TypeScript/Deno) for processing weather data.

## External APIs
- **Primary Weather:** OpenWeatherMap API (One Call API 3.0)
- **Marine Data:** Open-Meteo (Marine/Tide data)

## Future-Proofing (Phase 4)
- **Data Science:** Python (FastAPI) for the ML scoring engine.
- **Tracking Sync:** Integration with Garmin Connect and WOO APIs.