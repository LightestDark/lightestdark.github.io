# Portfolio site

Plain HTML. No build step or install.

- Publish: put everything in this folder at the root of your GitHub Pages repo (CNAME keeps wase.is-a.dev).
- Preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
- Edit text: the `P` list in `index.html` holds each project; the `X` list adds role, result, team or timeline, skills and the requirements table.
- Add a lesson learned: add `lesson:"..."` to that project in `X`.
- Add a photo: put it in `media/`, add `["file","caption"]` to the project's `figs`, and add a 900x600 `media/t-<id>.jpg` for the home page.
- Print portfolio: after editing the four main projects, open `index.html#print`, save as PDF (A4) over `Abdul-Wase-Khawar-portfolio.pdf`.
