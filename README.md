# ✓ My Tasks - Todo List Web App

A modern, fully-featured todo list web application built with React, Vite, and Tailwind CSS.

## Features

✅ **Add Tasks** - Easily add new tasks to your todo list
✅ **Mark Complete** - Check off completed tasks with a single click
✅ **Edit Tasks** - Click on any task to edit it inline
✅ **Delete Tasks** - Remove tasks you no longer need
✅ **Filter Tasks** - View all tasks, only active, or only completed tasks
✅ **Statistics** - See total, completed, and active task counts
✅ **Persistent Storage** - Your tasks are saved in browser localStorage
✅ **Responsive Design** - Works seamlessly on desktop and mobile devices
✅ **Modern UI** - Beautiful gradient background and smooth animations

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **JavaScript ES6+** - Modern JavaScript

## Project Structure

```
src/
├── App.jsx                 # Main app component with state management
├── App.css                # Global app styles
├── index.css              # Tailwind CSS imports
├── main.jsx              # React entry point
├── components/
│   ├── TodoForm.jsx      # Form component for adding new tasks
│   ├── TodoList.jsx      # List component for displaying tasks
│   └── TodoItem.jsx      # Individual todo item component
├── assets/               # Static assets
└── index.html           # HTML template
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Steps

1. **Navigate to project directory:**
```bash
cd "ToDo List"
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start development server:**
```bash
npm run dev
```

4. **Open in browser:**
Visit `http://localhost:5173/` in your web browser

## Usage

### Adding Tasks
1. Type your task in the input field
2. Click "Add" button or press Enter
3. The task appears at the top of the list

### Managing Tasks
- **Complete**: Click the checkbox to mark a task as completed
- **Edit**: Click on the task text to edit it inline
- **Save**: Click the ✓ button or press Enter to save changes
- **Cancel**: Click the ✕ button or press Escape to cancel editing
- **Delete**: Click the 🗑 button to remove a task

### Filtering Tasks
- **All**: View all tasks
- **Active**: View only incomplete tasks
- **Completed**: View only completed tasks

### Other Actions
- **Clear Completed**: Remove all completed tasks at once
- **Statistics**: View total, completed, and active task counts in real-time

## Data Persistence

Your tasks are automatically saved to the browser's localStorage. This means:
- Your tasks will remain even after closing the browser
- Clearing browser data will delete your tasks
- Each browser stores its own set of tasks

## Build for Production

To create an optimized production build:

```bash
npm run build
```

The built files will be in the `dist/` directory.

To preview the production build locally:

```bash
npm run preview
```

## Development

### Start Dev Server with Hot Reload
```bash
npm run dev
```

### Check for Errors
The app includes ESLint configuration for code quality checks.

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Features to Explore

1. **Auto-save**: Changes are saved instantly
2. **Click to edit**: Click any task text to edit it
3. **Inline validation**: Empty tasks cannot be added
4. **Responsive buttons**: Icons for quick actions
5. **Color-coded statistics**: Different colored cards for different metrics
6. **Smooth transitions**: Hover effects and animations

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Future Enhancements

Possible features for future versions:
- Task categories/tags
- Due dates
- Priority levels
- Task notes/descriptions
- Dark mode
- Task reminders
- Cloud synchronization
- Collaborative tasks

## Troubleshooting

**Port 5173 already in use?**
```bash
npm run dev -- --port 3000
```

**Clear node_modules and reinstall:**
```bash
rm -rf node_modules
npm install
```

**Tailwind styles not appearing?**
- Make sure `npm run dev` is running
- Check that Tailwind CSS is installed: `npm list tailwindcss`
- Try clearing browser cache (Ctrl+Shift+Delete)

## Support

For issues or feature requests, please open an issue in the project repository.

---

**Happy task managing! 🚀**
