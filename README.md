# Dead Shift

A 3D exploration and action game that runs in the browser, on a computer or a phone. Eighteen places, each with its own challenge.

It is a static site: `index.html` plus the `a` folder. There is nothing to build, and it makes no requests to other servers.

## Put it on GitHub Pages

1. Create a new repository on GitHub. On the free plan it must be public.
2. Add everything in this folder to it, with `index.html` at the top level. There are about 280 files and the website accepts only 100 at a time, so [GitHub Desktop](https://desktop.github.com) is easiest: clone the empty repository, copy these files into its folder, commit, then push.
3. In the repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two the game is at `https://YOUR-NAME.github.io/YOUR-REPOSITORY/`.

## Try it on your computer

Opening `index.html` by double-clicking will not work, because browsers block local files from loading each other. In this folder, run `python3 -m http.server`, then open <http://localhost:8000>.

## Credits

See [CREDITS.md](CREDITS.md).
