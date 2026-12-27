# BlogCraft - Project Plan

## 1. Project brief
BlogCraft is a React + Vite blog editor (CMS) where college students can write, edit, save drafts, and publish articles. No backend: initial posts from `posts.json`, user-created posts, drafts, and mock login stored in `localStorage`.

## 2. Pages and routes
- `/` - Home (Post List with search & category filter)
- `/posts/:id` - Post Detail
- `/editor` - Create New Post
- `/editor/:id` - Edit Existing Post
- `/my-posts` - My Posts (Published & Drafts)
- `/login` - Login / Register (mock auth)
- `/preview/:id` - Draft Preview
- `/profile` - Author Profile
- `*` - 404 Not Found

## 3. Tech stack
Vite + React, Tailwind CSS, shadcn/ui, React Router, Context API, localStorage

## 4. Folder structure
src/
  components/   Navbar, Footer, Layout, PostCard, FilterBar, EditorToolbar
  pages/        Home, PostDetail, Editor, MyPosts, Login, Preview, Profile, NotFound
  context/      BlogContext, AuthContext
  data/         posts.json
  assets/       images

## 5. Build order (core first)
- Wk 3: Layout + PostCard
- Wk 4: Tailwind + responsive grid
- Wk 5: shadcn/ui components
- Wk 6: State, search, category filter
- Wk 7: Routing + Post Detail
- Wk 8: Editor form + validation
- Wk 9: JSON + Context + localStorage
- Wk 10: My Posts (Drafts/Published)
- Wk 11: Mock Login + Profile
- Wk 12: Polish + accessibility
- Wk 13-15: Testing, README, demo

## 6. Decisions from /grill-me
- Added Draft Preview, Profile, and 404 Not Found pages.
- Mock login only using localStorage (noted as not real security).
- Empty states for search results and "My Posts".
- Confirmation popup before deleting a post.
- Hamburger menu on mobile screens + alt text on all images.

## 7. Risks
- Scope too big -> finish core CRUD (create, read, edit, delete) first.
- Messy state -> keep post logic in BlogContext.
- Inconsistent UI -> reuse components and Tailwind classes.
