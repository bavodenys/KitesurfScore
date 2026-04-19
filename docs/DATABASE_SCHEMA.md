# Database Schema (Supabase/PostgreSQL)

## Tables

### 1. `profiles`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | References auth.users |
| `display_name` | Text | User's nickname |
| `weight_kg` | Float | Crucial for the scoring algorithm |
| `skill_level` | Enum | [beginner, intermediate, advanced, pro] |
| `unit_pref` | Text | [metric, imperial] |

### 2. `gear`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique ID |
| `user_id` | UUID (FK) | Owner |
| `type` | Text | [kite, wing, board] |
| `brand_model` | Text | e.g., "North Reach" |
| `size` | Float | Size in m2 (for kites/wings) or Liters (for boards) |
| `total_hours` | Float | Incremented via logs for the "Gear Odometer" |

### 3. `spots`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique ID |
| `name` | Text | Name of the beach |
| `location` | PostGIS Point | Lat/Lng coordinates |
| `optimal_wind_dir` | Array[Text] | List of favorable directions (e.g., ["N", "NW", "W"]) |

### 4. `sessions` (The ML Goldmine)
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique ID |
| `user_id` | UUID (FK) | Who rode |
| `spot_id` | UUID (FK) | Where they rode |
| `gear_id` | UUID (FK) | Which kite/wing used |
| `forecast_score` | Int | The score the app predicted (0-100) |
| `user_rating` | Int | How the user actually felt (0-100) |
| `wind_avg` | Float | Logged wind speed during session |
| `timestamp` | Timestamptz | Date and time of session |