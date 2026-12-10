# Elevate Labs - Task 1: Data Cleaning and Preprocessing

## Dataset
- **Source:** Medical Appointment No Shows (`KaggleV2-May-2016.csv`)
- **Initial Shape:** 110,527 rows × 14 columns
- **Final Shape:** 110,521 rows × 14 columns

## Summary of Cleaning Steps
1. **Standardized Column Headers:** Converted all column names to lowercase `snake_case` and corrected spelling errors (`Hipertension` → `hypertension`, `Handcap` → `handicap`, `No-show` → `no_show`).
2. **Checked Missing Values & Duplicates:** Verified 0 null values and 0 exact duplicate rows across the dataset.
3. **Removed Invalid Records (6 rows removed):**
   - Removed 1 record with an impossible negative age (`-1`).
   - Removed 5 records where `appointment_day` occurred earlier than `scheduled_day`.
4. **Fixed Data Types & Date Formats:** Converted `patient_id` from `float64` to `int64`, and standardized `scheduled_day` (`dd-mm-yyyy HH:MM:SS`) and `appointment_day` (`dd-mm-yyyy`).
5. **Standardized Text Values:** Mapped `gender` codes (`F`/`M`) to `Female`/`Male` and formatted `neighbourhood` names to Title Case.
