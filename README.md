# React Tabs Component

A reusable **Tabs Component** built using **React** that displays one content panel at a time based on the selected tab. This project demonstrates dynamic rendering, state management, conditional styling, and component reusability—common concepts tested in frontend machine coding interviews.

## 🚀 Features

- ✅ Switch between tabs on click
- ✅ Only one tab remains active at a time
- ✅ Display content corresponding to the active tab
- ✅ Visual indication for the active tab
- ✅ Dynamic rendering using an array of tab objects
- ✅ Reusable and scalable implementation
- ✅ Clean and responsive UI

## 🛠️ Tech Stack

- React
- JavaScript (ES6+)
- CSS3

## 📖 How It Works

### Tab Data

The component stores all tabs inside an array of objects.

```javascript
const tabs = [
  {
    title: "HTML",
    content: "HTML Content",
  },
  {
    title: "CSS",
    content: "CSS Content",
  },
  {
    title: "JavaScript",
    content: "JavaScript Content",
  },
];
```

### State Management

The component maintains a single state to keep track of the currently active tab.

```javascript
const [activeTab, setActiveTab] = useState(0);
```

### Rendering

- Tab buttons are rendered dynamically using `map()`.
- Clicking a tab updates the active state.
- The active tab receives a different style.
- Only the corresponding content panel is displayed.

## 🧠 Concepts Practiced

- React Functional Components
- useState Hook
- Conditional Rendering
- Dynamic Rendering using map()
- Event Handling
- State Management
- Conditional Styling
- Component Reusability
- Clean UI Design

## 📸 Preview

> Add a screenshot or GIF of the component here.

## 💻 Installation

Clone the repository

```bash
git clone https://github.com/your-username/react-tabs.git
```

Navigate to the project directory

```bash
cd react-tabs
```

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

## 🎯 Learning Outcomes

Through this project, I learned:

- Managing UI state using React.
- Rendering components dynamically from data.
- Building reusable UI components.
- Applying conditional CSS classes.
- Updating UI based on state changes.
- Writing clean, scalable, and maintainable React code.

## 🚀 Future Improvements

- Keyboard navigation using Arrow Keys
- Home and End key support
- Accessibility (ARIA roles and attributes)
- Lazy loading of tab content
- Smooth transition animations
- Vertical tabs layout
- Closable and dynamic tabs
- Support for icons and badges

## 📄 License

This project is licensed under the MIT License.
