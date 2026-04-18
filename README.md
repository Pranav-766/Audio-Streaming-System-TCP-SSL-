# Secure Multi-Client Audio Streaming System

A robust, multi-threaded Python application for secure, real-time audio streaming. This system utilizes SSL-encrypted TCP connections and FFmpeg for on-the-fly transcoding from MP3 to PCM.

---

## 🚀 Features

* **Real-time Streaming:** Seamless MP3 to PCM conversion using FFmpeg.
* **SSL/TLS Security:** Fully encrypted communication channel for data privacy.
* **Multi-Client Support:** Handles concurrent users via a multi-threaded architecture.
* **Adaptive QoS:** Dynamic streaming rate adjustment based on client-side buffer health.
* **Buffered Playback:** Producer–consumer model using synchronized queues to prevent jitter.
* **Interactive Controls:** Real-time playback management (Pause, Next, Quit).

---

## 🏗️ Architecture

### Server
The server manages the music library and handles client requests:
* **Connection Listener:** Accepts SSL-wrapped connections.
* **Client Threads:** Each client is assigned a dedicated thread to manage streaming and commands.
* **Transcoding Engine:** Pipes MP3 data through FFmpeg to generate a raw PCM stream.

### Client
The client maintains a stable playback experience using three distinct threads:
1. **Network Thread:** Receives encrypted data and populates the buffer.
2. **Playback Thread:** Consumes the buffer and outputs to speakers via `PyAudio`.
3. **Command Thread:** Captures user input for playback control.

---

## 🛠️ QoS (Quality of Service) Mechanism

To ensure smooth playback over varying network conditions, the system monitors the buffer state:

| Buffer State | Signal Sent | Server Response |
|-------------|------------|-----------------|
| Buffer Low  | BUFFER_STARVING | Switches to Burst Mode to refill buffer quickly |
| Buffer OK   | BUFFER_HEALTHY  | Returns to Normal Mode to maintain steady flow |

---

## 💻 Technologies Used

* **Language:** Python 3.x  
* **Networking:** Socket Programming (TCP/IP), SSL/TLS  
* **Audio Engine:** FFmpeg (Transcoding), PyAudio (Playback)  
* **Concurrency:** Multithreading & Synchronized Queues  

---

## 📂 Project Structure

```text
.
├── server.py             # Main server application
├── client.py             # Client application & playback
├── generate_cert.py      # SSL/TLS certificate generator
├── songs/                # Directory for MP3 files
│   ├── song1.mp3
│   ├── song2.mp3
│   └── ...
└── README.md             # Project documentation
```

---

## ⚙️ Setup

1. Install dependencies:
   ```bash
   pip install pyaudio
   ```
2. Install FFmpeg and ensure it is added to your system PATH.
3. Generate SSL certificates:
   ```bash
   python generate_cert.py
   ```
   This will create:
   - `server_cert.pem`
   - `server_key.pem`
4. Add MP3 files to the `songs/` directory.

---

## ▶️ Running the Application

Start the server:
```bash
python server.py
```

Start the client (on the same network):
```bash
python client.py
```

---

## 🎮 Controls

- `p` → Pause / Resume playback  
- `n` → Skip to next song  
- `q` → Quit client and close connection  

---

## ⚙️ How It Works

- Client establishes an SSL-secured TCP connection with the server  
- Server sends the available song list  
- Client selects a song  
- Server uses FFmpeg to decode MP3 into PCM stream  
- Audio is transmitted in chunks over TCP  
- Client buffers incoming data using a queue  
- Playback thread consumes buffer and plays audio  
- QoS feedback adjusts streaming rate dynamically  

---

## ⚠️ Limitations

- Designed for local network usage  
- Thread-based model may not scale efficiently for large number of clients  
- Requires FFmpeg to be installed and accessible  

---

## 🔮 Future Improvements

- Asynchronous I/O for better scalability  
- Web-based client interface  
- Advanced buffering strategies  
- UDP-based streaming option

