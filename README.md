```markdown
# 🌐 Group DOM Manipulation Assignment

## 📚 Objective
Work as a team to build a small multi-page website and practice **JavaScript DOM Manipulation**.  
Each student will be responsible for **one page and one JavaScript file**.

---

# 📁 Project Folder Structure

```

project-folder
│
├── index.html
├── about.html
├── contact.html
├── gallery.html
├── privacy.html
│
├── css
│   └── style.css
│
├── js
│   ├── home.js
│   ├── about.js
│   ├── contact.js
│   ├── gallery.js
│   └── privacy.js
│
└── images

```

Each student must:
- Work on **one HTML page**
- Write JavaScript in **their own JS file inside the `js` folder**

---

# 👨‍💻 Task 1 — Home Page

**Files**
- `index.html`
- `js/home.js`

### Requirements
1. Display a **welcome message** using JavaScript.
2. Add a **button that changes the background color** of the page.
3. Create a **button that toggles Dark Mode / Light Mode**.
4. Display the **current date and time** on the page.
5. When the page loads, show an **alert welcoming the user**.

### DOM Skills Tested
- `getElementById`
- `querySelector`
- `addEventListener`
- `innerText`
- `style`

---

# 👨‍💻 Task 2 — About Page

**Files**
- `about.html`
- `js/about.js`

### Requirements
1. Add a button **"Show More Info"** that reveals hidden content.
2. Create a **button that changes the text color** of a paragraph.
3. Add a **counter showing how many times the button was clicked**.
4. Add a **button that changes the font size** of the text.
5. Display **student group members dynamically using JavaScript**.

### DOM Skills Tested
- `createElement`
- `appendChild`
- `classList`
- `textContent`

---

# 👨‍💻 Task 3 — Contact Page

**Files**
- `contact.html`
- `js/contact.js`

### Requirements
1. Create a **contact form** with:
   - Name
   - Email
   - Message
2. When the form is submitted:
   - Prevent page reload using JavaScript.
   - Show a **success message**.
3. Validate the form:
   - Name must not be empty.
   - Email must contain `@`.
4. Highlight empty fields using a **red border**.
5. Display a **thank you message including the user's name**.

### DOM Skills Tested
- `addEventListener`
- `preventDefault()`
- `value`
- Form validation
- DOM updates

---

# 👨‍💻 Task 4 — Gallery Page

**Files**
- `gallery.html`
- `js/gallery.js`

### Requirements
1. Display **4 images in a gallery layout**.
2. When an image is clicked:
   - Show a **larger preview**.
3. Add a **button to hide/show images**.
4. Add a **button that dynamically adds a new image**.
5. Show **image titles when hovering over images**.

### DOM Skills Tested
- `querySelectorAll`
- `addEventListener`
- `setAttribute`
- `createElement`

---

# 👨‍💻 Task 5 — Privacy Page

**Files**
- `privacy.html`
- `js/privacy.js`

### Requirements
1. Display a **privacy policy text section**.
2. Add a **checkbox: "Accept Privacy Policy"**.
3. Disable the **Submit button** until the checkbox is checked.
4. When the policy is accepted:
   - Show a **thank you message**.
5. Add buttons to **increase and decrease the text size**.

### DOM Skills Tested
- `checked`
- `disabled`
- `classList.toggle`
- DOM events

---

# 🧪 Assessment Criteria

| Skill | Marks |
|------|------|
| HTML Structure | 20 |
| DOM Manipulation | 30 |
| JavaScript Logic | 20 |
| UI Interaction | 15 |
| Code Organization | 15 |

**Total: 100 Marks**

---

# ⭐ Bonus Task (Optional)

Create a **navigation menu** that:

- Appears on every page
- Highlights the **active page using JavaScript**

Example:

```

Home | About | Contact | Gallery | Privacy

```

The current page should have a **different color or style**.

---
```
