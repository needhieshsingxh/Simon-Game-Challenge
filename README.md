# 🎮 Simon Game

A classic memory game built with HTML, CSS, and JavaScript. Test your memory by following the sequence of colored buttons!

![Simon Game](https://img.shields.io/badge/Game-Simon-brightgreen) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

## 🎯 About The Game

Simon is a classic electronic memory game where players must repeat a sequence of lights and sounds. The game creates a series of tones and lights and requires the player to repeat the sequence. If the player succeeds, the series becomes progressively longer and more complex. Once the player fails, the game is over.

## 🚀 Features

- **Progressive Difficulty**: Each level adds one more step to the sequence
- **Visual Feedback**: Buttons light up and animate when pressed
- **Sound Effects**: Each color has its own distinctive sound
- **Game Over Animation**: Screen flashes red when you make a mistake
- **Responsive Design**: Clean, retro-style interface
- **Keyboard Controls**: Press any key to start/restart the game

## 🎮 How to Play

1. **Start**: Press any key to begin the game
2. **Watch**: Observe the sequence of colored buttons that light up
3. **Repeat**: Click the buttons in the same order you saw them
4. **Progress**: Successfully complete the sequence to advance to the next level
5. **Challenge**: Each level adds one more button to the sequence
6. **Game Over**: Make a mistake and the game ends - press any key to restart

## 🛠️ Technologies Used

- **HTML5**: Structure and layout
- **CSS3**: Styling and animations
- **JavaScript (ES5)**: Game logic and interactivity
- **jQuery**: DOM manipulation and event handling
- **Google Fonts**: "Press Start 2P" font for retro gaming feel

## 📁 Project Structure

```
Simon Game/
├── index.html          # Main HTML file
├── index.js            # Game logic and functionality
├── styles.css          # Styling and animations
├── sounds/             # Audio files
│   ├── blue.mp3       # Blue button sound
│   ├── green.mp3      # Green button sound
│   ├── red.mp3        # Red button sound
│   ├── yellow.mp3     # Yellow button sound
│   └── wrong.mp3      # Game over sound
└── README.md          # Project documentation
```

## 🎵 Audio Files

The game includes sound effects for each colored button:
- 🟢 **Green**: green.mp3
- 🔴 **Red**: red.mp3
- 🟡 **Yellow**: yellow.mp3
- 🔵 **Blue**: blue.mp3
- ❌ **Wrong**: wrong.mp3 (played on game over)

## 🖥️ How to Run

1. **Clone or Download** this repository
2. **Open** `index.html` in any modern web browser
3. **Play** the game immediately - no installation required!

### Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge
- Any modern browser with JavaScript enabled

## 🎨 Game Mechanics

### Game Flow
1. Game starts with level 1
2. A random color is added to the sequence
3. The sequence is displayed to the player
4. Player must click buttons in the correct order
5. If correct, level increases and sequence grows
6. If incorrect, game over screen appears

### Key Functions
- `nextSequence()`: Generates the next level and adds a random color
- `playSound()`: Plays audio for button presses and game events
- `animatePress()`: Provides visual feedback for button interactions
- `checkAnswer()`: Validates player input against the game pattern
- `startOver()`: Resets game variables for a new game

## 🔧 Customization

### Adding New Colors
To add more colors to the game:
1. Add the color to the `buttonColours` array in `index.js`
2. Create corresponding HTML elements in `index.html`
3. Add CSS styles for the new color in `styles.css`
4. Include the sound file in the `sounds/` directory

### Adjusting Difficulty
- Modify timing in `setTimeout()` functions to change animation speed
- Adjust the `Math.random()` multiplier to change color selection
- Change animation durations in CSS for different visual effects

## 🎯 Learning Objectives

This project demonstrates:
- **DOM Manipulation**: Using jQuery to interact with HTML elements
- **Event Handling**: Keyboard and mouse event listeners
- **Game Logic**: Implementing game states and win/lose conditions
- **Array Methods**: Managing game patterns and user input
- **Audio Integration**: Playing sounds programmatically
- **CSS Animations**: Creating engaging visual feedback
- **Responsive Design**: Building layouts that work on different screen sizes

## 🐛 Known Issues

- Audio may not autoplay in some browsers due to autoplay policies
- Game requires modern browser with JavaScript enabled

## 🚀 Potential Enhancements

- [ ] Add difficulty levels (speed variations)
- [ ] Implement high score tracking
- [ ] Add mobile touch support optimization
- [ ] Include streak counter
- [ ] Add sound toggle option
- [ ] Implement different game modes
- [ ] Add visual themes/skins

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

---

**Enjoy playing Simon Game! 🎮**

*Challenge yourself and see how long of a sequence you can remember!*