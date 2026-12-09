# macOS Portfolio

A single-file personal portfolio that looks and feels like a macOS desktop. No build step, no dependencies: edit `index.html` and upload it to any static host.

**English** · [Türkçe](README.tr.md)

![Preview](docs/screenshots/desktop.jpg)

## Features

- **Desktop:** Draggable icons, rubber-band selection, right-click menus, a Dock and a menu bar
- **Windows:** Movable windows that can be maximized with the green button or by double-clicking the title bar
- **Finder:** Projects, About and Games folders with a sidebar and back/forward navigation
- **Widgets:** Profile, calendar, analog clock and your latest GitHub commit
- **Projects:** A window per project with an auto-scrolling image gallery, plus a "Projelerim" window that lists them all
- **Terminal:** Commands such as `help`, `ls`, `open <project>`, `neofetch` and `sudo hire-me`
- **Games:** Snake, an endless runner and tic-tac-toe
- **Settings:** Light/dark theme, four wallpapers and a Turkish/English language switch
- **Simple view:** Switch to a plain, classic web page with one click
- **Mobile:** A home screen with folders on phones; works on tablets too

> The interface comes in Turkish and English. Visitors can switch in System Settings; the default follows the browser language.

## Screenshots

| | |
|---|---|
| ![Project window with gallery](docs/screenshots/project.jpg) | ![System Settings](docs/screenshots/settings.jpg) |
| Project window with gallery | System Settings |
| ![Games](docs/screenshots/games.jpg) | ![Terminal](docs/screenshots/terminal.jpg) |
| Games | Terminal |

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="On a phone" width="260"><br>On a phone</p>

## Make it yours

All content comes from two configuration objects in `index.html`. You do not need to touch anything else.

### `ME`: personal details

| Field | Description |
|---|---|
| `name`, `role` | Your name and title. Shown in the page title and the widgets |
| `tagline` | One-sentence introduction in the welcome widget |
| `about` | Output of the `about` terminal command |
| `location` | Location shown in the profile widget |
| `chips` | Technologies shown in the profile widget and in `neofetch` |
| `story` | The About window: `headline`, `paragraphs` and the simple-view `titles` |
| `email` | Used by the Mail window and contact links |
| `handle` | Host name in the terminal (`visitor@handle`) |
| `github` | Your GitHub username. The latest-commit widget and repo list are fetched from it |
| `linkedin` | Your LinkedIn profile URL. Leave it empty to hide the LinkedIn icons |
| `skills` | Skills table in the About window, as `["Title","Description"]` rows |
| `en` | English versions of any of the fields above, shown when the visitor picks English |

### `PROJECTS`: your projects

```js
{
  id: "web",                          // unique short name (terminal: open web)
  title: "Sample Website",
  meta: "Website · Live",             // small label above the title
  c: ["#34d399", "#047857"],          // icon gradient colors
  icon: "star",                       // one of the icons in the I object
  img: "img/ornek-site.svg",          // a single image (optional)
  shots: [["img/1.png", "Caption"]],  // or an auto-scrolling gallery (optional)
  desc: "What the project does.",
  result: "<b>Live:</b> example.com",
  tags: ["React", "Node.js"],
  links: [["Source code", "https://github.com/..."]],
  en: { title: "...", desc: "..." }   // English overrides (optional)
}
```

Available icons: `star`, `phone`, `cube`, `notch`, `game`, `db`, `monitor`, `flask`, `file`, `term`, `git`, `link`, `mail`, `list`.

Put your images in the `img` folder and reference them in `img` or `shots`.

## Deploy for free

### GitHub Pages

1. Fork this repository or click **Use this template**.
2. Edit the `ME` and `PROJECTS` objects in `index.html`.
3. Go to **Settings → Pages**, choose **Branch: `main`** and save.
4. After a few minutes the site is live at `https://your-username.github.io/repo-name/`.

To use your own domain, enter it under **Custom domain** in the Pages settings and add the DNS records GitHub shows you at your domain registrar.

### Other hosts

The site is fully static, so you can also drag and drop the folder onto Cloudflare Pages, Netlify or Vercel.

## Run locally

Any static server works:

```bash
npx serve .
# or
python -m http.server 8000
```

## License

[MIT](LICENSE). Use, modify and share it however you like.
