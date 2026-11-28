# VoiceSaathi Prototype

A mobile-friendly Telugu farmer-support demo.

## Run locally
Open `index.html` in a modern browser. Microphone speech recognition works only in browsers that support the Web Speech API and may require HTTPS. Typing remains available as a fallback.

## Run with Docker
```bash
docker build -t voicesaathi .
docker run --rm -p 8080:80 voicesaathi
```
Then open http://localhost:8080

## Important
This is a prototype demonstration, not a live agricultural advisory service. It does not fetch real-time weather or market prices. Users should verify important decisions with official agriculture sources or local experts.
