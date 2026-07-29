# M. Yameen - Developer Portfolio

A clean, responsive, and modern personal portfolio website designed to showcase projects, skills, and goals. This project is built using HTML5 and CSS3, featuring a responsive layout that works beautifully across mobile and desktop devices.

## 🚀 Live Demo & Preview
You can view the portfolio by opening the [Untitled-1.html](file:///c:/Users/Hp/Desktop/ict%20project/Untitled-1.html) file directly in any web browser.

---

## ✨ Features

- **Responsive Design:** Optimized for mobile, tablet, and desktop screens using CSS Media Queries.
- **Navigation Menu:** Smooth navigation bar that allows quick jumping to different sections (Home, Projects, About, Contact).
- **Projects Showcase:** Highlighted list of developed projects, including:
  - *Portfolio Website:* Built using multiple technologies.
  - *C++ Calculator:* A console-based calculator application.
- **About Me:** Section sharing personal educational background (transition from Pre-Medical to Computer Science).
- **Skills Directory:** Visual tags highlighting technical competencies (HTML5, CSS3, JavaScript).
- **Interactive Contact Form:** A fully styled contact form configured to use Formspree for handling form submissions.

---

## 🛠️ Technologies Used

- **HTML5:** Semantic tags for structured layout.
- **CSS3:** Custom CSS variables (`--primary-color`, `--dark-color`, etc.), Flexbox, CSS Grid, and custom styling for form inputs and buttons.

---

## 📂 Project Structure

```text
ict project/
│
├── Untitled-1.html         # Main website file containing HTML and CSS
├── README.md               # Documentation of the project (this file)
└── pic/                    # Assets folder for profile photos and images
    └── image.jpg.jpg       # Profile picture used in the home section
```

---

## ⚙️ How to Run Locally

1. **Clone or Download** this directory to your computer.
2. Double-click the [Untitled-1.html](file:///c:/Users/Hp/Desktop/ict%20project/Untitled-1.html) file to open it in your default web browser (Chrome, Edge, Firefox, or Safari).

---

## ✍️ Customizing the Portfolio

To personalize this portfolio with your own details, edit the [Untitled-1.html](file:///c:/Users/Hp/Desktop/ict%20project/Untitled-1.html) file:

### 1. Update Personal Info & Photo
Locate the home section and replace the placeholder text and image path:
```html
<section id="home">
    <img src="pic/your-image-name.jpg" alt="Profile Image" class="profile-img">
    <h1>Your Name</h1>
    <p>Your Title (e.g., Web Developer | Designer)</p>
</section>
```

### 2. Update Projects
Modify the grid items in the `#projects` section to add your own work:
```html
<div class="project-card">
    <h3>Project Title</h3>
    <p>Description of your project and what technologies you used.</p>
    <a href="link-to-demo">Demo</a> | <a href="link-to-code">Code</a>
</div>
```

### 3. Setup the Contact Form
To receive email submissions, sign up at [Formspree](https://formspree.io) and replace the action URL with your unique Formspree form ID:
```html
<form class="contact-form" action="https://formspree.io/f/YOUR-FORM-ID" method="POST">
```
