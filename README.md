# 📚 Mini E-Learning Platform Prototype

This is a simple, single-page prototype for a mini e-learning system built entirely with **HTML, CSS, and vanilla JavaScript**. It demonstrates core functionality like course listing, detail viewing, and progress tracking based on completion status.

## ✨ Features

* **Course Listing:** A clean home page displaying all available courses.
* **Course Detail View:** A dedicated page showing the course description, lessons, and completion progress.
* **Progress Tracking:** Courses can be toggled as **Completed** via a dedicated button.
* **Dynamic UI:** The UI updates instantly to show completion tags, a 100% progress bar, and disables the completion button once marked.
* **Clean Design:** Simple and clean visual design with subtle hover effects on course cards and buttons.

## 🛠️ Technology Stack

* **HTML5:** Structure and content.
* **CSS3:** Styling and layout (all inline within the `<style>` tags).
* **JavaScript (ES6+):** Data storage (using a JSON array) and DOM manipulation for rendering and state management.

## 🚀 Getting Started

This project is a single-file application and requires no complex setup or dependencies.

1.  **Save the Code:** Copy the entire provided HTML/CSS/JS code into a text file.
2.  **Name the File:** Save the file as `index.html`.
3.  **Run:** Open the `index.html` file directly in any modern web browser (e.g., Chrome, Firefox, Safari).

## 💡 How It Works

The entire application logic resides within the `index.html` file:

* **Data:** Course data is stored in a JavaScript array named `courses`.
* **Views:** The application switches between two main HTML sections (`#course-list` and `#course-detail`) by manipulating their `display` CSS property.
* **State Management:** The `completed` property within the course objects is updated directly by the `markCourseCompleted()` JavaScript function.

---

## 📌 Next Steps for Development

This prototype can be extended by adding features such as:

* **Granular Lesson Progress:** Allow users to mark individual lessons complete.
* **Local Storage Persistence:** Use `localStorage` to save course completion status so it persists after the browser is closed.
* **Routing:** Separate the logic into multiple files and use a simple client-side router (like Hash Routing) for cleaner URLs.