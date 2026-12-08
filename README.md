# DHWANI – Real-Time Multilingual Speech Recognition & Transcription Studio

DHWANI is a browser-based speech-to-text application designed to convert spoken language into text in real time. It provides a simple and interactive transcription experience with language selection, transcript management, speech playback, and a history dashboard.

The application supports Hindi and English speech recognition and allows users to save, search, organize, and export their transcripts.

## Features

- **Real-Time Speech Recognition** – Convert speech into text while speaking.
- **Multilingual Support** – Choose Hindi, English (India), or English (US).
- **Live Transcription** – View interim and recognized text during recording.
- **Transcript Management** – Create, view, edit, and delete saved transcripts.
- **Transcript History** – Access previously saved transcriptions.
- **Search and Filter** – Find transcripts and organize them.
- **Favorites** – Mark important transcripts for quick access.
- **Speech Playback** – Listen to text using browser text-to-speech.
- **Audio Visualization** – Visualize microphone input while recording.
- **Export Options** – Export transcripts as CSV or download the SQLite database.
- **Local Data Storage** – Store transcript data in the browser using SQLite and LocalStorage.

## Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Browser APIs
- Web Speech API – Speech recognition
- MediaDevices API – Microphone access
- Web Audio API – Audio analysis and visualization
- Speech Synthesis API – Text-to-speech playback

### Database
- SQLite
- SQL.js – SQLite compiled to WebAssembly
- LocalStorage – Persist database and application settings in the browser

## How It Works

1. The user selects a language and starts recording.
2. The browser requests microphone permission.
3. Speech recognition processes the user's voice and displays the recognized text.
4. The user can save the transcription with a title and additional details.
5. Saved transcripts are stored in a local SQLite database.
6. Users can access their transcript history, search, edit, delete, favorite, and export transcripts.

## Getting Started

### Prerequisites

- A modern browser that supports the Web Speech API.
- Microphone access.
- Internet connection to load the SQL.js library and Google Fonts from their CDNs.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Naveenkumar2913/Transcription-Studio.git
   ```

2. Open the project folder:

   ```bash
   cd Transcription-Studio
   ```

3. Open the project using a local development server.

   If you use Visual Studio Code, install the **Live Server** extension, then right-click `index.html` and select **Open with Live Server**.

4. Allow microphone access when prompted by the browser.

5. Select your preferred language and start transcribing.

> Microphone access and speech recognition may not work when opening the HTML file directly. Run the application through localhost or another secure context.

## Database

The application uses SQLite through SQL.js, which runs SQLite in the browser using WebAssembly.

The transcript database includes fields such as:

- Transcript ID
- Title
- Content
- Language
- Duration
- Word count
- Confidence
- Favorite status
- Source
- Created date
- Updated date

The database is persisted in browser LocalStorage. This means transcripts are stored locally in the browser rather than in a remote database server.

## Project Structure

```text
Transcription-Studio/
│
├── index.html
├── README.md
└── ...
```

The application is implemented primarily as a browser-based frontend. The main HTML file contains the user interface, styling, and JavaScript functionality.

## Browser Compatibility

Speech recognition support depends on the browser and its implementation of the Web Speech API.

For the best experience, use a modern browser with speech recognition support and grant microphone permission.

If speech recognition is unavailable, the application may use its built-in demonstration fallback.

## Limitations

- Speech recognition depends on browser support and may rely on browser-provided recognition services.
- Recognition accuracy may vary depending on language, accent, microphone quality, and background noise.
- The current implementation does not use a dedicated backend server.
- Transcript data is stored locally in the browser and is not automatically synchronized across devices.
- Clearing browser storage may remove locally saved transcripts unless they have been exported.

## Future Improvements

- Integrate an open-source speech recognition model such as Whisper or Vosk.
- Add a backend API for speech processing and transcript management.
- Support a server-side database such as MySQL or PostgreSQL.
- Add user authentication and cloud synchronization.
- Improve streaming transcription and multilingual mixed-language recognition.

## License

This project is developed for educational and demonstration purposes.
