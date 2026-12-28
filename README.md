# ASES website

- `site/` is the finished website. Open `site/index.html` to view it. Upload everything inside `site/` to your web host.
- `vercel.json` tells Vercel to show the `site/` folder. Keep it where it is.
- `source/` is where you make changes. After any change, run `node ases-website/source/build.mjs` from the folder that contains `ases-website` to rebuild `site/`. This needs [Node.js](https://nodejs.org), which is free. Do not edit files in `site/` directly, because each build replaces them.

## What to edit

| To change | Edit |
|---|---|
| Phone numbers, email, WhatsApp number, social links, address | `source/settings.json` |
| Services, courses, FAQs, industries | `source/content.json` |
| Projects | `source/projects.json` |
| Articles (switched off now; set `insights` to `true` in `source/settings.json` to bring the Insights tab back) | `source/articles.mjs` |
| Dashboard pictures in the slider | `source/dashboards.json`, with the picture files beside it. If there is a `source/originals/` folder, it holds the uncovered picture: keep it private. It is never copied to the site |
| Colours and layout | `source/style.css` |

## Fill in before launch (`source/settings.json`)

- `domain`: for example `https://www.yourdomain.com`. The sitemap and canonical links are created once this is set.
- `formEndpoint`: the address from a form service such as Formspree. While it is empty, the forms open the visitor's email app or WhatsApp.
- `social`: for example `[{"name": "LinkedIn", "url": "https://..."}]`
- `address` and `mapsLink`: once the office address is final.
- `analyticsId` and `searchConsoleCode`: from Google Analytics and Google Search Console.

## The pop-up form

"Start Your Project" opens from every consultation button. On the home page it also opens by itself once per visit, on screens wider than a phone. `popupDelaySeconds` in `source/settings.json` sets the wait; use `0` to stop it opening by itself.

## Adding a project (`source/projects.json`)

```json
[{
  "name": "Project title",
  "by": "company",
  "client": "",
  "location": "Lahore",
  "sector": "Roads and Highways",
  "duration": "12 months",
  "description": "Short description of the scope and objectives.",
  "services": ["Project Planning and Scheduling", "Progress Monitoring"],
  "contributions": "What was actually delivered.",
  "image": ""
}]
```

Use `"by": "individual"` for work done in earlier employment. The site then labels it as individual professional experience. Leave `client` empty unless the client has agreed to be named.

## Company profile PDF

`source/company-profile.pdf` is copied into the site at each build. If the text changes, rebuild, open `source/profile.html` in a browser, print it to PDF with background graphics on and save it over `source/company-profile.pdf`, then rebuild.
