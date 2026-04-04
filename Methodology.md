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

3.** Backend and Frontend:**
     
 When a user interacts with the Frontend (like clicking "ADD"), it sends a Signal to the Backend. The Backend then processes the logic—performing the math, updating the account data, and saving it to the JSON file. Once the data is processed, the Backend sends a response back to the Frontend by calling a refresh function. This tells the UI to update the labels on the screen so the user immediately sees their new balance. For the Expense Bot, the Backend also acts as a bridge, sending the user's balance and question to the Gemini API and then displaying the AI's answer back in the chat window.

4.**Decisions & Trade-offs:**

* **Simple Files vs. Databases:** I chose to use a JSON file instead of a big database because my app is for one person at a time. It's much faster to set up for a school project and easy to read.
* **One Window Design:** Instead of having five different windows pop up, I kept everything in one window that changes its content. This makes the app feel smoother and less messy.
* **Local Storage:** I decided to keep the JSON file in the same folder as the script. This makes the app "portable" so it works on any computer.

