
# BlogCraft — Blog Editor (CMS)

BlogCraft is a Vite + React front-end Blog Editor (CMS) designed for college students to write, edit, save drafts, and publish articles. For the initial coursework phases, there is no backend: initial posts are loaded from `posts.json`, while drafts, published posts, and mock authentication are persisted in `localStorage`.

## Project Brief
- **Topic:** Campus & tech blog editor (CMS)
- **Who writes:** Students and authors creating drafts or publishing posts
- **Who reads:** Readers browsing, searching, and filtering articles by category
- **Current status:** Week 1 setup & Week 2 UI planning (`plan.md` & Figma wireframes)

## Tech Stack
- **Framework:** Vite + React
- **Styling:** Tailwind CSS & shadcn/ui (planned)
- **Routing & State:** React Router, Context API, `localStorage`
- **Design:** Figma (wireframes & user flow)

## Planned Pages & Routes
- `/` — Home (Post List, search, category filter)
- `/posts/:id` — Post Detail
- `/editor` — Create New Post
- `/editor/:id` — Edit Existing Post
- `/my-posts` — My Posts (Published & Drafts)
- `/login` — Login / Register (mock auth)
- `/preview/:id` — Draft Preview
- `/profile` — Author Profile
- `*` — 404 Not Found

## Folder Structure
```text
src/
  components/   # Navbar, Footer, Layout, PostCard, FilterBar, EditorToolbar
  pages/        # Home, PostDetail, Editor, MyPosts, Login, Preview, Profile, NotFound
  context/      # BlogContext, AuthContext
  data/         # posts.json
  assets/       # images
