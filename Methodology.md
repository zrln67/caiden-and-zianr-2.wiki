**1. Core features:**
* **Login and Sign Up:** A custon system that handles user is built. When the user signs up, the app creates a new key in a Phyton dictionary with the username and saves the password with a starting balance of $0.00. When the user logins, the app checks if the username exists in the JSON file and if the password matches exactly.
* **Adding and Spending Money:** We wrote a function that takes the number the user typed in and either adds it or subtracts it from the total balance. Error check was made using `try-except` so the app wont crash if the user accidentaly wrote letters instead of numbers.
* **Expense Bot(AI):** We integrated the Gemini AI API that uses Gemini AI as the bot because we don't have the neccesary skill set to make an AI. When the user ask a question, the code sends the current balance to the AI so it can give real advice based on the user's money.
* **Saving Data:** Since we didn't want the app to delete everything when closed, a JSON file is used to store data. Its like a text file that the code can read and write containing the data of the user.

**2. Technologies used:**

PySide6 - This is the library used to make the window, buttons and layout.
***
Gemini API- A string of letters and numbers that is needed so the code can use Gemini AI.
***
JSON - A simple way to store account data and balance without needing a huge database.
***
Qt Style Sheets(QSS) - It works similarly to CSS (Cascading Style Sheets) in web development, allowing developers to change colors, backgrounds, borders and layouts of widgets without changing the underlying code.
***

3. Backend and Frontend
The Frontend is the


