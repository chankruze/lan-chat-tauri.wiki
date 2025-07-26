### ✅ **Baseline: Chat + Persistence**

1. **Peer-to-peer messaging** (you already have this started).

2. **Persistent chat history**:

   * Store messages locally (e.g., SQLite or file-based JSON).
   * Maintain a simple structure: `{peer_id, timestamp, message, direction}`.
   * On reconnect, show past messages from the local DB.

3. **Reconnect detection**:

   * When a known peer re-joins, fetch their `peer_id` and show previous chat history.
   * Optionally, let users rename peers for familiarity.

### 🔥 **Engaging Features to Boost Usage**

Here are trendy features you can add **on top of a local-only (LAN) chat system**:

#### 1. **File Sharing**

* Drag and drop files to send over WebSocket/QUIC.
* Show progress, allow image previews, etc.
* Use the same peer discovery and channel for transfers.

#### 2. **"Nearby Drop" for URLs or Notes**

* Like AirDrop for quick note or link sharing.
* You can broadcast a note/URL to all online peers with one click.

#### 3. **LAN Multiplayer Mode for Games**

* Embed basic mini-games (e.g., Tic Tac Toe, Uno, quiz battle).
* Use your peer events to create real-time lobbies.
* Add leaderboard per session.

#### 4. **Temporary Group Chat**

* Allow creation of a “LAN Room” (just multi-peer WebSocket).
* Group messaging until peers leave the network.
* Could use a broadcast WebSocket channel.

#### 5. **Presence & Typing Indicators**

* Show `typing...` when a peer is active.
* Show online/away status with small avatars or emojis.

#### 6. **LAN Clipboard Sync**

* Sync clipboard items across devices on LAN.
* Use a hotkey or small GUI to “send clipboard to all”.

#### 7. **Voice Notes or PTT**

* Record short audio messages and send them over WebSocket.
* Store in local chat history like WhatsApp voice notes.

#### 8. **Zero-Config Web Chat Bridge**

* Embed a local web server that allows others to join from a browser.
* They don’t need the native app — perfect for guests.

#### 9. **QR Code Device Pairing**

* Generate a QR code to share your peer ID for easy connection.
* Could be a nice UI trick for mobile → desktop.

### 🧠 **Ideas to Make It Feel Polished**

* **Name & Avatar system** (stored locally per peer).
* **Dark Mode** (just Tailwind theme toggle).
* **LAN Notifications** (Toast when peer joins or sends message).
* **Export Chat Logs** (for shared memory/archive).

### 🛠️ Storage Suggestions

For persistence:

* **SQLite via `rusqlite` or `sqlx`**.
* Use Tauri’s `app-data-dir` for storage location.
* Or fallback to simple **JSON per peer** if you're keeping it lightweight.

### 🧪 Experimental / Wow Factor

* **LAN Live Whiteboard** (broadcast SVG strokes).
* **Multiplayer Drawing Game** (like Gartic Phone or Skribbl).
* **LAN Dashboard Widgets** (custom weather, media, tasks).

