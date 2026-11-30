# Memory Match

A simple and interactive memory matching game built with Vue 3 and Tailwind CSS. Players can create a custom game board, arrange word tiles, and find matching pairs before the timer runs out.

## Features

- Customizable game board (2×2 up to 8×8).
- Add and arrange words in the Board Editor.
- Drag-and-drop tile positioning.
- Countdown timer.
- Move counter and matched-pair tracking.
- Visual feedback for correct and incorrect matches.
- Restart game while retaining the configured tile positions.
- Responsive game board layout.

## Technologies Used

- Vue 3
- JavaScript
- Tailwind CSS 4
- Vite

## Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd memory-match
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL provided by Vite in your browser.

## Build for Production

```bash
npm run build
```

## Preview Production Build

```bash
npm run preview
```

## How to Play

1. Configure the number of rows, columns, and game duration.
2. Enter words into the board tiles.
3. Arrange the tiles using drag and drop.
4. Start the game.
5. Select two tiles to find matching word pairs.
6. Match all pairs before the timer reaches zero.

## License

This project is open-source and available for personal and educational use.
