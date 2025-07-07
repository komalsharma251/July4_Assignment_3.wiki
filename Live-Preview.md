# 🚀 Live Preview

Welcome to the **Live Preview** section of the Portfolio Website Generator Wiki.  
This feature is designed to give users — and developers — instant feedback as they build, customize, and test their portfolio sites in real time.

---

## 🧩 What is Live Preview?

**Live Preview** allows users to:

- See their portfolio **update in real time** as they input their data
- Instantly switch between different templates
- View the final version of their site **before downloading**
- Debug layout issues and test responsiveness — right in the browser

> This is especially useful for developers building or testing templates!

---

## ⚙️ How It Works (Under the Hood)

The preview engine is built with **Handlebars.js** (or EJS), which compiles user data into your selected HTML template.

### 🧠 Behind the Scenes:

1. User data is collected via form inputs
2. Selected template HTML (e.g., `classic-dev/index.html`) is loaded dynamically
3. Template contains `{{placeholders}}` (e.g., `{{name}}`, `{{projects}}`)
4. A JavaScript function:
   ```js
   const compiled = Handlebars.compile(templateString);
   const output = compiled(userData);
The compiled HTML is injected into the preview <iframe>, isolated from the main UI

Live changes are tracked with event listeners (input, change, etc.)

🔍 How to Use the Live Preview
Open the Live App

Enter your:

Name

Bio

Skills

Projects (with links & descriptions)

Choose a template from the template selector

Instantly preview your portfolio in the right panel

Click Download ZIP when you're happy with the result

💡 Dev Tips: Debugging with Live Preview
Open DevTools inside the preview iframe (right-click → Inspect)

Use console.log() in your template script blocks

Watch for missing Handlebars data (null values or typos in placeholders)

Test responsiveness with mobile/desktop toggles in browser DevTools

Try breaking layout on purpose to see how it degrades (graceful fallback!)

🧪 Testing Your Own Template
Clone the repo locally

Add your new template in /templates/your-template-name/

Insert valid Handlebars placeholders

Add the template to the config file (templates.json)

Run a local server (e.g., with Live Server or Vite)

Open the app and select your template — live preview will render it automatically

🛤️ Upcoming Preview Features
🎨 Real-time color and font customization

📱 Device view switcher: Desktop / Tablet / Mobile

🕶️ Dark mode toggle preview

📂 GitHub repo → auto-project import preview

🔁 Template hot-reloading for developers

🙌 Want to Contribute?
You can help improve the live preview engine! Ideas include:

Adding animations

Improving iframe sandboxing

Creating reusable UI components

Enhancing accessibility testing tools
