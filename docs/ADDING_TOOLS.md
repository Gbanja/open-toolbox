# Adding or editing tools

1. Open `index.html` and find `const CATS=[`.
2. Add a row to a category's `items`:
   `["Tool name", G+"owner/repo", "What it does.", "Why it fits you.", "How to earn with it.", "P"]`
3. To add a category, add `{id:"slug", name:"Name", blurb:"One line.", items:[...]}`.
4. Check the repo is active (recent commits) and read its LICENSE before choosing the code.
5. Open the page and search for the new tool to confirm it renders.

## Adding an AI tool
Add the same 6-item row to `AI.<category id>` (the `const AI={` object after `CATS`). It appears in that category's highlighted "AI tools" section and in the "AI tools only" filter.
