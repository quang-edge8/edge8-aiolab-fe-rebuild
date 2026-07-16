# AI Officer — UI Rework Prototype (throwaway)

Standalone HTML mockups of the Coursera-style UI rework. **Not wired into the React app** —
static pages for design review only. Content is **real**, pulled from the running app on
`:3000` (AI Officer program · Agentic AI series · 6 missions).

## Run

Open any page in a browser (needs internet — loads Tailwind + fonts from CDN):

```powershell
start prototype/home.html
```

Pages link to each other: home → mission (Continue) → challenge (Continue).

## Pages

| File | What it is | Status |
|------|-----------|--------|
| `home.html` | Home + Certification merged, Coursera style. Missions list is **data-driven** (edit the `MODULES` array in the script). | ✅ |
| `mission.html` | Mission page (AI Program Planning): progress, Challenges, Materials/Textbook, My Catalogue. AI Buddy is a **floating** icon (does not auto-open). | ✅ |
| `challenge.html` | Challenge page: chat + **ACTIVITIES** sidebar + **zoom in/out** (focus mode) icon. | ✅ |

## Editing content

- **Missions on the home page** → edit the `MODULES` array near the bottom of `home.html`.
- **Activities on the challenge page** → edit the `ACTIVITIES` array in `challenge.html`.
- **Catalogue items on the mission page** → edit the `ARTIFACTS` array in `mission.html`.

## Covered from `rework-ui.docx`

- Horizontal top nav / breadcrumb (no vertical sidebar)
- Home + Certification merged into one Coursera-style page
- Removed: My Catalogue + inline AI Buddy section from home; **Details to know**
- "AI Fundamentals" → **AI Officer**; "Try free for 7 days" → **Start Enrolling**
- Kept **What you'll learn** / **Skills you'll gain** in a left content column
- "See how employees…" → **Trusted by Georgetown University, DOXA talent, Entrepreneurs'
  Organization** (real logos in `assets/`)
- Missions section = Coursera "modules" layout (icon+text "What's included", **Module details**
  toggle, **Show/Hide info about module content**) — real content types: challenge / activities / textbook
- Promo banner repurposed as a **Leadership** advertisement
- **AI Buddy** = floating icon → right chat panel with **New chat** + back-to-conversation; never auto-opens
- Challenge page **zoom in/out** icon → hides the ACTIVITIES sidebar and expands the chat, and back

## Design tokens (measured from the reference Coursera page)

Source Sans Pro · text `#0D0F12` · primary blue `#0056D2` · headings weight **600** ·
H1 44/52 · section titles 28/600 & 20/600 · button radius 8px.

Throwaway code — lives on this branch, out of `main`.
