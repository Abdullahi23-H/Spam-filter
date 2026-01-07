Spam Filter Project
Overview

This is a simple Spam Filter web application built with HTML, CSS, and JavaScript.
The app detects spam-like messages by checking for common spam phrases, including variations where letters are replaced with numbers (e.g., "free" → "fr33").

Users can type a message, click a button to check it, and the app will:

Warn if the message looks like spam

Display the original message if it does not contain spam

Clear the input automatically after a few seconds

This project demonstrates regular expressions, DOM manipulation, and basic user interaction in JavaScript.

Features

Detects common spam phrases using regex patterns

Handles character substitutions (e.g., e → 3, o → 0)

Provides instant feedback to the user

Automatically clears input after 2 seconds

Responsive and simple UI

Technologies Used

HTML

CSS

JavaScript (vanilla)

Regular Expressions (for spam detection)

How to Use

Open index.html in a browser

Type your message in the input field

Click the Check Message button

See the result displayed below the input

If spam → warning message

If not spam → your original message appears

Example

Input: free money → Output: Oh no! This looks like a spam message.

Input: Hello, how are you? → Output: Hello, how are you?

Future Improvements

Add more spam patterns

Highlight spam words in the message

Store history of checked messages

Improve UI/UX with animations and styling
