# Syntaxhub_Encrypted_Chat_App
AES-256-GCM encrypted chat: server.py runs a threaded TCP server — decrypts, logs, rebroadcasts. client.py connects with an encrypted handshake, splits send/receive across threads. EncryptedChat.jsx mirrors the logic in-browser via Web Crypto API. Fresh 96-bit IV per message; PSK auth, GCM tamper detection.
