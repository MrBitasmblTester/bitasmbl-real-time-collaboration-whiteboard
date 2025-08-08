# Real-Time Collaboration Whiteboard

## Description
A collaborative, interactive whiteboard accessible via web browsers, supporting real-time drawing for multiple users on desktop and mobile devices. Ideal for remote teamwork, education, and brainstorming sessions.

## Tech Stack
- HTML5 Canvas for drawing interface
- JavaScript for functionality
- Socket.IO (WebSocket) for real-time synchronization
- Node.js server for session management and persistence
- Touch and pointer events support for mobile compatibility

## Installation
1. Clone the repository:

```bash
git clone https://github.com/bitasmbl/bitasmbl-real-time-collaboration-whiteboard.git
```
2. Navigate into the project folder:

```bash
cd bitasmbl-real-time-collaboration-whiteboard
```
3. Install dependencies:

```bash
npm install
```
4. Start the server:

```bash
npm start
```
5. Open `http://localhost:3000` in your browser to access the whiteboard.

## Usage
- Use mouse or touch to draw on the whiteboard.
- Multiple users can join the same session and see each other’s drawings in real-time.
- The state of the whiteboard is saved, so users can rejoin and continue collaborating.

## Implementation Overview
Follow these main steps to build or customize:
1. Set up a responsive `<canvas>` element for drawing.
2. Implement pointer events (mouse/touch) to enable drawing.
3. Use Socket.IO to send drawing data to the server.
4. Optimize network traffic with batching or throttling for smooth performance.
5. Persist session data on the server to restore previous state upon rejoining.

## When you are done, submit the project from your profile: [https://bitasmbl.com/home/profile](https://bitasmbl.com/home/profile)