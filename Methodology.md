**1. Core Features & Implementation**

* **Adaptive User Session Management:**
The system handles user authentication via a localized JSON lookup.

* New Users: Automatically initialized with a structured data template (balance, empty history, and vault defaults).

* **Existing Users:** On login, the system triggers a Catch-Up Logic that scans for "Automatic" bills that may have become due while the app was closed, ensuring the balance is accurate to the current system date.

* **Dynamic Transaction Engine:**
Processes manual income and spending using a Mode-Based logic (plus vs minus). All inputs undergo real-time validation via try-except blocks to prevent crashes from non-numeric or empty strings.

* **Automated Recurring Bill Manager:**
Developed a specialized scheduler that supports Daily, Weekly, Monthly, and Yearly cycles. It utilizes datetime object arithmetic to calculate the next billing date and can operate in two modes:

* **Manual:** Alerts the user when a bill is overdue.

* **Automatic:** Silently deducts the amount and updates the next date upon application startup.

* **The Saving Vault (Lock System):**
A specialized "Savings" feature that moves liquid funds into a locked state. The logic uses an ISO-formatted timestamp to verify if the "release time" has passed.

* **Constraint:** Funds are strictly untouchable until the timer expires, simulating real-world fixed-term deposits.

**2. Technologies Used**

* **PySide6 (Qt for Python):** Used as the primary GUI framework. We utilized QStackedWidget to manage a "Single-Window" experience, swapping between the Login, Dashboard and Bill Management views without window clutter.

* **JSON (Local Database):** Acts as a lightweight, human-readable database. It allows the system to remain portable (no SQL server required) and makes debugging easier for educators or reviewers.

* **Python Datetime/Timedelta:** Crucial for the "time-aware" features. It handles the logic for calculating future dues and vault expiration.

* **QSS (Qt Style Sheets):** Implemented a high-contrast dark theme. Colors are used semantically: Green (#22C55E) for profit, Red (#EF4444) for debt/expenses, and Gold (#EAB308) for the Savings Vault.

**3. Backend & Frontend Architecture**

The application follows an Event-Driven Signal Architecture:

* **Trigger:** A user clicks a button (e.g., "Pay Now" or "Save Bill").

* **Processing:** The logic layer updates the Python dictionary representing the user's data.

* **Persistence:** The save_data() method immediately serializes the dictionary to users_data.json to prevent data loss.

* **UI Sync:** The refresh_ui() function is called, which clears and reconstructs the lists (QListWidget) using custom Row Rendering. This ensures that the UI always reflects the "Single Source of Truth" (the JSON file).

4. Design Decisions & Trade-offs

* **QListWidgetItem Custom Widgets:** Instead of simple text lists, we used setItemWidget to embed interactive buttons (Edit/Pay/Delete) directly into each row. This provides a modern, "App-like" feel compared to standard desktop software.

* **ISO Formatting for Dates:** We chose isoformat() for date storage. While less readable than "MM/DD/YYYY" inside the raw JSON, it is standard for machine parsing and ensures the math logic never breaks across different computer regions.

* **Negative Balance Support:** Unlike simple trackers, our system allows the balance to go negative, turning the label Red. This was a deliberate choice to help users track "Total Debt" rather than just "Liquid Cash."