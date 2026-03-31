\# 📁 Web Serial Terminal \& File Sender



Web application for sending data via COM port (Serial) with line-by-line file sending, manual input, and flexible configuration options.



\## 🌟 Features



\### 🔌 COM Port Management

\- Web Serial API support (Chrome/Edge)

\- Configurable baud rate (9600, 19200, 38400, 57600, 115200)

\- Real-time incoming data display

\- Automatic detection of available ports



\### 📝 Manual Sending

\- Send custom strings with selectable line endings

\- Enter key support for quick sending

\- Line ending options: CR+LF, LF, CR, or none



\### 📄 File Sending

\- Line-by-line text file sending (.txt, .csv, .log)

\- Adjustable interval between lines (from 100 ms)

\- Progress display

\- Sending control:

&#x20; - ▶ Start sending

&#x20; - ⏸ Pause (preserves position)

&#x20; - ▶ Resume

&#x20; - ⏹ Full stop



\### 📋 Logging

\- Color-coded message types:

&#x20; - 🟢 Information (green)

&#x20; - 🔵 Success operations (blue)

&#x20; - 🟠 Sent data (orange)

&#x20; - 🟣 Received data (purple)

&#x20; - 🟡 Pause/stop (yellow)

&#x20; - 🔴 Errors (red)

\- Display options:

&#x20; - Timestamps (on/off)

&#x20; - Show received data

&#x20; - Timestamps after newline characters

\- Log export to text file



\### 🎨 Interface

\- Responsive design (works on any screen)

\- Modern gradient design

\- Connection and sending status indicators

\- Dark theme for log area



\## 🚀 Getting Started



\### Requirements

\- Browser with Web Serial API support:

&#x20; - Google Chrome 89+

&#x20; - Microsoft Edge 89+

&#x20; - Opera (Chromium-based)

\- HTTPS or localhost (security requirement)

\- Physical or virtual COM device



https://github.com/melodictsk/web-serial/blob/c47c1a68e32fd2c294455551ca5a8e69a8351875/web-serial.html

