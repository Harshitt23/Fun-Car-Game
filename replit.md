# Traffic Signal Game

## Overview
A simple interactive browser-based game where players control a car and must follow traffic light rules to avoid getting traffic fines (challans). Built with pure HTML, CSS, and JavaScript.

## Current State
- **Status**: Fully functional and deployed
- **Type**: Static frontend web application
- **Server**: Python HTTP server on port 5000
- **Last Updated**: October 24, 2025

## Project Architecture

### Tech Stack
- **Frontend**: Pure HTML5, CSS3, JavaScript (no frameworks)
- **Server**: Python 3.11 built-in HTTP server
- **Deployment**: Configured for Replit autoscale deployment

### File Structure
```
/
├── index.html          # Main game HTML
├── app.js             # Game logic and interactivity
├── style.css          # Styling and layout
├── images/            # Game assets
│   ├── car img.jpg    # Car sprite
│   └── vecteezy_...jpg # Road background
└── README.md          # Original project documentation
```

### Game Features
1. **Interactive Controls**: Start/Stop buttons to control car movement
2. **Traffic Signal System**: Automatic light cycling (Red → Yellow → Green) every 3 seconds
3. **Violation Detection**: Alert when car crosses on red light
4. **Automatic Reset**: Car loops back after crossing the screen

### Technical Implementation
- Car moves 8px every 50ms when active
- Traffic lights cycle every 3 seconds
- Violation detection when car crosses signal threshold on red
- Responsive design adapts to screen size

## Replit Configuration

### Workflow
- **Name**: Server
- **Command**: `python -m http.server 5000`
- **Port**: 5000 (webview)
- **Type**: Static file server

### Deployment
- **Target**: Autoscale (static website)
- **Run Command**: `python -m http.server 5000`

## Recent Changes
- **2025-10-24**: Initial import and setup
  - Reorganized project structure (moved from Car-Game-main/)
  - Added missing game images via stock image tool
  - Configured Python HTTP server on port 5000
  - Set up deployment configuration for Replit
  - Created project documentation

## User Preferences
None specified yet.

## Known Issues
- Minor 404 error for favicon.ico (cosmetic only, doesn't affect functionality)
