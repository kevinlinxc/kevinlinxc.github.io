# kevinlinxc.github.io

A directory of my projects, served at https://kevinlinxc.github.io.

It's one static `index.html` that reads my public repos from the GitHub API in the
visitor's browser, so new repos show up on their own. The repos named in `FEATURED`
at the top of the script are shown first, in that order. Repos with GitHub Pages
turned on get an "Open site" link to `https://kevinlinxc.github.io/<repo>/`.
Forks, archived repos and anything in `HIDE` are left out.

Don't add a custom domain (CNAME) to this repo: GitHub would then redirect every
project site under kevinlinxc.github.io to that domain. kevinlinxc.com is deployed
separately, from the kevinlinxc.com repo, through Cloudflare.
