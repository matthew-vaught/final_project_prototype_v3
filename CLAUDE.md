# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an interactive NFL quarterback decision-making visualization built with D3.js. The project presents an educational scrollytelling experience that helps users understand the complexity of playing quarterback in the NFL through interactive visualizations and a quarterback simulation game.

## Architecture

### Data Structure

The project uses NFL Next Gen Stats tracking data:

- **Play Data Format**: Each play is stored as JSON with frame-by-frame tracking
  - `players`: Object containing player tracking data (position, speed, acceleration, direction)
  - `frames`: Array of position data for each 0.1 second increment
  - `output_players`: Post-throw player positions (after ball is released)
  - `supplementary`: Game metadata (teams, scores, coverage type, play description)
  - `ball_throw_x/y`, `ball_land_x/y`: Ball trajectory coordinates
  - `throw_frame`: Frame number when ball is thrown

- **Manifest Files**:
  - `plays_manifest.json`: Index of regular plays in `plays/` directory
  - `qb_mode_plays_manifest.json`: Index of QB simulation mode plays in `qb_plays/` directory
  - `available_plays.json`: Legacy format listing game_id and play_id pairs

### Core Components

1. **Scrollytelling Sections** (index.html):
   - Hook: Introduces the problem (Section 1)
   - Broadcast Comparison: Shows what TV misses (Section 2)
   - Solution: Explains the visualization approach (Section 3)
   - Tutorial Sections: Frame tracking, decision comparison, coverage understanding (Sections 4-6)
   - Quarterback Mode: Interactive game simulation (Section 7)
   - Interactive Sandbox: Free exploration with all controls (Section 11)

2. **JavaScript Modules**:
   - `visualization.js`: Main visualization engine for interactive sandbox (Section 11)
     - Prefixed with `viz` to avoid conflicts (e.g., `vizPlayData`, `vizCurrentFrame`)
     - Handles D3.js field rendering, player movement, ball trajectory
     - Manages play/pause animation, frame slider, trail rendering

   - `qb_simulate.js`: Quarterback game mode implementation (Section 7)
     - Prefixed with `qb` to avoid conflicts (e.g., `qbPlayData`, `qbCurrentFrame`)
     - Implements game logic for selecting receivers
     - Tracks user decisions vs optimal decisions
     - Handles scoring and feedback

   - `scroll-animations.js`: Section-based scroll behavior and IntersectionObserver logic

3. **Styling**:
   - `styles.css`: Main component styles
   - `scroll-styles.css`: Scroll-specific animations and section transitions

## Development Commands

### Running Locally

Since this is a static site with no build process, simply open `index.html` in a browser:
- Double-click `index.html`, or
- Use a local server: `python -m http.server 8000` then visit `http://localhost:8000`

### No Build System

This project has no package.json, no dependencies to install, and no build commands. All code runs directly in the browser.

## Code Organization Principles

### Namespace Separation

The codebase uses prefixed global variables to avoid conflicts between the two main visualization systems:
- **Sandbox mode** (Section 11): Uses `viz` prefix (`vizPlayData`, `vizSvg`, `vizCurrentFrame`)
- **QB mode** (Section 7): Uses `qb` prefix (`qbPlayData`, `qbSvg`, `qbCurrentFrame`)

Both systems need similar state (current frame, play data, SVG references) but operate independently.

### Field Coordinate System

- **X-axis**: Horizontal field position (0-120 yards, includes end zones)
- **Y-axis**: Vertical field position (0-53.3 yards, field width)
- **Play Direction**: Indicated by `play_direction` field ("left" or "right")
- **Orientation/Direction**: Player angles in degrees (0-360)

### Team Colors

NFL team colors are defined in `vizTeamColors` object using official team abbreviations (e.g., 'KC', 'DET', 'SF').

## Data Flow

1. **Play Loading**:
   - User clicks "Randomize Play" button
   - JavaScript reads from manifest files
   - Fetches individual play JSON from `plays/` or `qb_plays/` directory
   - Initializes D3 visualization with play data

2. **Frame Animation**:
   - Frame 1 to `max_frame`: Input frames (pre-throw)
   - Frame `max_frame` + 1 onwards: Output frames (post-throw, ball in flight)
   - Frame slider and play/pause controls update `currentFrame`
   - D3 renders player positions interpolated from tracking data

3. **QB Mode Decision Flow**:
   - Play loads, animates to pause point (typically frame ~18)
   - User selects a receiver from available options
   - User clicks "Throw It!" to submit decision
   - System compares user choice vs actual QB target
   - Feedback shown with correctness and play outcome

## Important Implementation Details

### Avoiding Common Pitfalls

1. **DOM Scoping**: When adding features, ensure you scope to the correct section:
   - Section 11 (Sandbox): `document.getElementById('interactive').querySelector(...)`
   - Section 7 (QB Mode): `document.getElementById('tutorial-randomize').querySelector(...)`

2. **Frame Counting**: Remember that total frames = input frames + output frames. The `throw_frame` marks the transition.

3. **Player Data Access**:
   - Input frames: `playData.players[playerId].frames[frameIndex]`
   - Output frames: `playData.output_players[playerId].frames[frameIndex]`
   - Not all players have output frames (only relevant to the play)

4. **Responsive Scaling**: Field scales dynamically based on container width. Use `xScale` and `yScale` functions, don't hardcode pixel values.

## Key Features to Understand

- **Trails**: Player path visualization showing previous positions
- **Coverage Annotation**: Defensive scheme labels (Cover 2, Man, etc.) from supplementary data
- **Time to Throw**: Calculated from frame timing, displayed in seconds
- **Separation Tracking**: Distance between receiver and nearest defender
- **Catch Probability Model**: Used in QB mode to determine optimal decisions (mentioned but not explicitly visible in code reviewed)
