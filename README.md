# WebRTC Test Project

A simple peer-to-peer video chat demo built with HTML, CSS, JavaScript, WebRTC, and Agora RTM for signaling.

Users can create or join a room from the lobby, share camera and microphone streams, and use basic controls to toggle camera, toggle microphone, or leave the call.

## Features

- Room-based peer connection using a URL room code
- WebRTC video/audio streaming
- Agora RTM signaling for offers, answers, and ICE candidates
- Camera, microphone, and leave controls

## Setup

1. Create an Agora project and get an App ID.
2. Add the App ID in `main.js`.
3. Open `lobby.html` with a local server.
4. Enter the same room name in two browser tabs or devices to test a call.

## References

This project was based on the PeerChat WebRTC example by Dennis Ivy: [dennisivy/PeerChat](https://github.com/dennisivy/PeerChat/tree/master).

Tutorial video reference: [YouTube tutorial](https://www.youtube.com/watch?v=QsH8FL0952k&t).
