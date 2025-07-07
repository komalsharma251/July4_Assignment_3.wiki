# 🎨 Templates — Portfolio Website Generator

Welcome to the **Templates** section of the Portfolio Website Generator!  
This page is dedicated to showcasing all available portfolio templates and guiding developers on how to create and contribute their own.

---

## 🧾 Available Templates

| Template Name | Description | Preview |
|---------------|-------------|---------|
| **Classic Dev** | Clean, single-page layout with dark mode and resume-style structure | ![classic-dev](assets/templates/classic-dev.png) |
| **Modern Grid** | Card-based layout for projects with a bold, modular design | ![modern-grid](assets/templates/modern-grid.png) |
| **Minimalist** | Lightweight and focused on content — great for students | ![minimalist](assets/templates/minimalist.png) |
| **Designer View** | Image-first layout, perfect for showcasing visual work | ![designer-view](assets/templates/designer-view.png) |

> 📦 Each template is fully responsive and downloadable as static HTML/CSS. You can preview, select, and export them using the app UI.

---

## 🛠 Template File Structure

Each template lives inside the `templates/` directory and follows this simple structure:

templates/
├── classic-dev/
│ ├── index.html ← Main template file (with Handlebars placeholders)
│ ├── style.css ← Template-specific styles
│ └── preview.png ← Optional preview image

markdown
Copy
Edit

### 🧩 Template Naming Rules

- Folder name should be **kebab-case**
- Must include a working `index.html` with Handlebars placeholders (e.g., `{{name}}`, `{{projects}}`)
- Optional `preview.png` (600px wide recommended)
- Include your template in `templates.json` or `template-config.js` if applicable

---

## ✍️ How to Create a New Template

1. **Fork the repo**  
2. **Create a new folder** inside `/templates`
3. **Add your `index.html` and `style.css`**
4. Use supported Handlebars placeholders:
   ```html
   <h1>{{name}}</h1>
   <p>{{bio}}</p>
   {{#each projects}}
     <div class="project">
       <h3>{{title}}</h3>
       <p>{{description}}</p>
     </div>
   {{/each}}
Add a preview.png (optional but encouraged)

Submit a pull request!

🧠 Placeholder Reference
Placeholder	Description
{{name}}	Full name
{{bio}}	Bio or summary
{{skills}}	List of skills
{{projects}}	Array of projects (each has title, description, link, etc.)
{{contact.email}}	Email
{{contact.linkedin}}, {{contact.github}}	Social links

🔄 Template Live Preview Support
When your template is added:

It will automatically appear in the UI template selector

Clicking it renders a real-time preview using JavaScript and Handlebars

The final downloadable version includes all user-filled data

🙌 Want to Contribute a Template?
Great! We welcome all design styles — clean, flashy, artistic, minimal, anything! Just make sure:

Code is semantic and responsive

Handlebars placeholders are used

CSS is scoped (no global resets or framework collisions)

You tested it in the preview UI

Start by visiting the Contributing Guide and open a pull request 🚀