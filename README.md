# Kanye Quotes

A simple GUI application that displays random Kanye West quotes with a single click!

## About

This project uses the **Kanye Rest API** to fetch random Kanye West quotes and displays them in a graphical user interface built with Python's Tkinter library. Click the Kanye button to get a new quote!

## Features

- 🎨 Simple and elegant GUI interface
- 🔄 Fetch random Kanye West quotes on demand
- 📱 Interactive button-based user experience
- 🌐 Real-time API integration with Kanye Rest API

## Requirements

- Python 3.x
- `tkinter` (usually comes pre-installed with Python)
- `requests` library

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Tarush-cpu/kanye-quotes.git
cd kanye-quotes
```

2. Install required dependencies:
```bash
pip install requests
```

## Usage

Run the application:
```bash
python main.py
```

Once the window opens:
1. Click the **Kanye button** to display a random Kanye West quote
2. Click again for another quote
3. Close the window to exit

## Project Structure

```
kanye-quotes/
├── main.py           # Main application script
├── background.png    # Canvas background image
├── kanye.png         # Button image
└── README.md         # This file
```

## How It Works

The application makes HTTP requests to the **Kanye Rest API** (`https://api.kanye.rest`) to fetch random quotes. When you click the Kanye button, the `get_quote()` function:

1. Fetches a JSON response from the API
2. Extracts the quote text
3. Updates the canvas with the new quote

## API Reference

- **Endpoint**: `https://api.kanye.rest`
- **Method**: GET
- **Response**: JSON containing a random Kanye West quote

## License

This project is open source and available under the MIT License.

## Author

Created by [Tarush-cpu](https://github.com/Tarush-cpu)

---

Enjoy your Kanye quotes! 🎤
