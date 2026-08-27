# Typing Master ⌨️✨

A sleek, modern Python-based typing speed and accuracy testing application. Built using `tkinter` for the GUI and `pygame` for sound effects, this app helps you improve your typing skills across multiple difficulty levels. 

**Developed by:** Anil Shingare

## ✨ Features

- **Multiple Difficulty Levels**: Choose from Basic, Intermediate, Advanced, and Pro paragraphs.
- **Real-Time Statistics**: 
  - Tracks **WPM (Words Per Minute)**.
  - Calculates typing **Accuracy (%)**.
  - 60-second countdown **Timer**.
- **Visual Feedback**:
  - Highlights the current character you need to type.
  - Colors correct characters and flags mistakes in red.
- **Sound Effects**: Audio feedback for correct keystrokes and errors.
- **Dynamic Controls**: Reset your session anytime or "Switch-Up" to get a new random paragraph from the same difficulty level.
- **Custom Footer**: Professional UI touch with a copyright footer.

## 🛠️ Prerequisites

Make sure you have Python installed on your system (Python 3.6+ recommended).
You will also need the `pygame` library for the sound effects.

```bash
pip install pygame
```
*(Note: `tkinter` is pre-installed with the Python standard library on Windows. Linux users might need to install it via their package manager, e.g., `sudo apt-get install python3-tk`)*

## 🚀 Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/typing-master.git
   cd typing-master
   ```

2. **Add Sound Files**:
   The app uses two sound files for audio feedback. Place them in the same folder as your Python script:
   - `click.wav` (Played on a correct keystroke)
   - `error.wav` (Played on an incorrect keystroke)
   
   *(If you don't add these files, the app will still run perfectly fine without sound thanks to built-in error handling.)*

3. **Run the App**:
   ```bash
   python main.py
   ```

## 📦 How to create an `.exe` file (Windows)

If you want to share this app as a standalone executable without requiring others to install Python:

1. Install PyInstaller:
   ```bash
   pip install pyinstaller
   ```
2. Build the `.exe`:
   ```bash
   pyinstaller --noconsole --onefile main.py
   ```
3. You will find your `main.exe` in the newly created `dist` folder. 
4. **Important:** Remember to copy your `click.wav` and `error.wav` files into the same directory as your `.exe` file!
