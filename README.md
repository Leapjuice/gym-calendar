# Gym Calendar

A beautiful, dark-themed workout tracking calendar web application. Track your gym routines throughout the month with an intuitive Google Calendar-style interface.

![Gym Calendar Preview](https://via.placeholder.com/800x400/0a0a0b/b8ff57?text=Gym+Calendar)

## Features

- **Monthly Calendar View** - Browse workouts by month with a clean, intuitive grid layout
- **Dark Theme** - Sleek dark UI with electric lime accents for a modern aesthetic
- **Click-to-Add** - Click any day to open a modal and add your workout
- **Workout Details** - Track exercise name, sets, reps, and optional notes
- **Visual Display** - Workouts appear on the calendar with color-coded indicators
- **Data Persistence** - All workouts saved to localStorage (survives page refreshes)
- **Month Navigation** - Previous/Next month buttons plus "Today" quick navigation
- **Keyboard Shortcuts** - Arrow keys to navigate months, Escape to close modals
- **Responsive Design** - Works beautifully on desktop and mobile devices

## Getting Started

### Option 1: Open Directly

Simply open the `index.html` file in any modern web browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

### Option 2: Local Development Server

Run a local server for the best experience:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (if installed)
npx serve .
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## Usage

1. **Navigate Months** - Use the ← → arrows or click "Today" to return to the current month
2. **Add a Workout** - Click on any day to open the workout modal
3. **Enter Details** - Fill in exercise name, sets, and reps (notes are optional)
4. **Save** - Click "Save Workout" to add it to the calendar
5. **View** - Workouts appear as lime-colored bars on the calendar day
6. **Delete** - Click the × on any workout in the modal to remove it

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| ← | Previous month |
| → | Next month |
| Escape | Close modal |

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, grid layout, animations
- **Vanilla JavaScript** - No frameworks, pure browser APIs
- **localStorage** - Client-side data persistence

## Project Structure

```
gym-calendar/
├── index.html    # Complete application (HTML + CSS + JS)
└── README.md     # This file
```

## Browser Support

Works in all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

## Customization

### Changing Colors

Edit the CSS variables at the top of the `<style>` section in `index.html`:

```css
:root {
  --accent-lime: #b8ff57;    /* Change the accent color */
  --bg-surface: #131316;       /* Change the surface background */
  --text-primary: #f0f0f2;     /* Change the text color */
}
```

### Adding More Fields

1. Add a new input field in the HTML form
2. Add the field to the `addWorkout()` function in JavaScript
3. Display it in the `renderWorkoutList()` function

## License

MIT License - Feel free to use this for personal or commercial projects.

---

Built with 💪 for fitness enthusiasts
