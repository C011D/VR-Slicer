# VR Slicer — static HTML/CSS/JS prototype

No custom Node server or backend. PC and phone connect peer-to-peer through PeerJS/WebRTC (PeerJS's public signaling service is used to establish the connection).

## Run it
1. Upload these files to a static host that serves HTTPS (GitHub Pages, Netlify, etc.). The PC and phone should both open the hosted site.
2. On PC, open `index.html`. It displays a four-character connection code.
3. On the phone, open `controller.html`, enter the PC code and connect.
4. Tap **Enable Motion** and grant orientation permission, then calibrate if needed.

For GitHub Pages, put files in repository root and enable Pages from Settings → Pages. Static HTML files alone cannot host across devices from your PC without a shared URL or local network server; a hosted HTTPS site is easiest. PeerJS's public signaling service is used, while motion data is exchanged directly over WebRTC once paired.
