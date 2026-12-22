# ahmedmahmoudmd.org

The files behind https://ahmedmahmoudmd.org.

- `site/index.html`: the home page (text, styling and animation are all in this one file)
- `site/portrait.jpg`: the portrait photo
- `netlify.toml`: tells Netlify to publish the `site` folder

Only files inside `site` appear on the website. Once Netlify is linked to this
repository, a change saved to the `main` branch goes live automatically.

The first copy was taken from the live site on 22 December 2026.

## Weekly cardiology update

- `site/weekly/index.html`: the weekly page. It does not change from week to week.
- `site/weekly/episodes.json`: the list of episodes, newest first.
- `site/weekly/2026-12-22/`: one episode, with its own `index.html` and `narration.mp3`.

To add an approved episode:

1. Copy the newest episode folder, name the copy after the new date, and replace
   its `index.html` and `narration.mp3`. Keep the `window.episode` block and the
   `?embed` line at the end of the script, because the weekly page uses them to
   play, pause and jump.
2. Add a block at the top of the list in `episodes.json`. `id` is the date and
   `folder` is the folder name with a slash after it. `kind` is `prevention` or
   `intervention`. `start`, `closing` and `seconds` are times in seconds and must
   match the episode. `sources` inside a finding are positions in that episode's
   own source list, counted from 1.
3. Save to `main`. The page puts the new episode on top and moves the previous
   one to the archive.

This repository is public, so keep drafts that are not approved out of it.

## Risk calculator (test version)

`site/calculator/` is the ASCVD risk calculator, at https://ahmedmahmoudmd.org/calculator/.
It is a finished build, so do not edit it here. The source is in
https://github.com/Amahmoud44/Claude. To update it, run
`npx expo export --platform web` there and replace everything in this folder with
the new `dist` folder. It is marked as a test version. The home page menu and a home page button link to it.
