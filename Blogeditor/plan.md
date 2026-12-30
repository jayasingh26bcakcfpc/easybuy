# BlogEditor — Project Plan

## Overview
React + Vite + Tailwind web app for college students to draft, view, and manage blog posts using a JSON file + `localStorage` (no backend).
Time budget: 3 hours/week for 15 weeks.

## Pages & Wireframes
- **Home** (`Home screen.png`): list/grid of blog posts, search/filter, "New Post" button.
- **Editor** (`Editor Screen.png`): title, tags/category, content textarea, live preview, save draft / publish.
- **Post Details** (`Post Details Screen.png`): full post view, edit button, delete option.

## Folder Structure
- `src/data/posts.json`
- `src/components/` (Navbar, PostCard, EditorForm, MarkdownPreview)
- `src/pages/` (HomePage, EditorPage, PostDetailsPage)
- `src/utils/storage.js`

## Data Model (Post)
- `id`, `title`, `excerpt`, `content`, `tags[]`, `status` (`draft` | `published`), `updatedAt`

## Build Order
1. Setup Vite + Tailwind + JSON seed + `localStorage` helper
2. Home page with post cards
3. Post Details page
4. Editor page + create/edit/delete
5. Polish, responsive check, basic keyboard/ARIA accessibility

## Risks & Mitigations
- `localStorage` quota/data loss -> add JSON export/import backup.
- Scope creep (auth, rich-text plugins) -> keep plain text/Markdown + tags only.