**1. Core Features**

**Login and Sign Up:** A custom system that handles user data. When a user signs up, the app checks if the username already exists to prevent duplicates. If unique, it creates a new dictionary entry with the password and a starting balance of ₱0.00. Upon login, the app checks the JSON file for matching credentials. If it's a new user, a pop-up asks for an Initial Starting Balance.

**Adding and Spending Money:** Functions process deposits and expenses. Inputs are validated using **try-except** to handle non-numeric errors. The History List now includes Action Buttons (📝 and ✕) for editing or deleting transactions, with a safeguard that prevents the user from deleting their Initial Balance entry.

**Expense Bot (AI):** Integrated via the google-genai library. The bot uses a QThread (AIWorker) to prevent the UI from freezing while generating responses. It acts as a financial coach, receiving context from the user's current balance to provide tailored advice.

**Income Vault (Lock System):** A specialized feature allowing users to "lock" money for a set duration (minutes, hours, or days). It includes logic for early withdrawal penalties (10% fee) to encourage better saving habits.

**Persistent Data:** All data is stored in users_data.json. This ensures that even if the computer restarts, the user's net worth, history, and vault timers remain exactly as they left them.

**2. Technologies Used**

**PySide6:** The framework for the GUI, using QStackedWidget to swap pages seamlessly.

**Gemini API (google-genai):** Used to connect to the gemini-3.1-flash-lite-preview model for fast, intelligent financial feedback.

**JSON:** A lightweight data-interchange format used as our primary "database."

**Qt Style Sheets (QSS):** A custom dark-themed UI with high-contrast colors (Green for profit, Red for expenses, Blue for buttons). We used Inline Styles and !important CSS flags to force consistent sizing on smaller UI elements like the history action buttons.

**3. Backend and Frontend Logic**

The app follows a Signal-Driven Architecture:

Trigger: User clicks a button (e.g., "DEPOSIT").

Signal: The Frontend sends the input data to the Backend function process_money.

Logic: The Backend performs the math, updates the dictionary, and writes to users_data.json.

Refresh: The Backend calls refresh_ui(), which loops through the transaction history and rebuilds the list labels and action buttons with specific styles to ensure they are small and square (22x22px).

AI Bridge: For the chat, the Backend sends the user's prompt to Gemini and uses a Signal to "callback" the UI once the AI has finished talking.

**4. Decisions & Trade-offs**

**JSON over SQL:** Chose JSON for portability and simplicity in a school project. It allows the teacher to open the data file in a simple text editor to see how the accounts are structured.

**Inline Styling for Buttons:** To ensure the Delete (✕) button didn't stay "too big," we chose to use hardcoded inline styles (setStyleSheet) inside the loop. While less "clean" than a global CSS file, it was the most effective way to override the default button padding.

**Single-Window Navigation:** Used QStackedWidget instead of multiple QDialogs. This keeps the user experience focused and prevents "window clutter" on the desktop.

**Initial Balance Protection:** A deliberate design choice was made to hide the delete button for the first transaction. This prevents the user from accidentally "orphaning" their balance and breaking the math logic of the history.

