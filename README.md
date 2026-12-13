# kevinlinxc.github.io

A directory of my projects, served at https://kevinlinxc.github.io.

It's one static `index.html` that reads my public repos from the GitHub API in the
visitor's browser, so new repos and new Pages sites show up on their own. Repos with
GitHub Pages turned on are listed under "Live sites" and link to
`https://kevinlinxc.github.io/<repo>/`. Forks and archived repos are left out.

Don't add a custom domain (CNAME) to this repo: GitHub would then redirect every
project site under kevinlinxc.github.io to that domain. kevinlinxc.com is deployed
separately, from the kevinlinxc.com repo, through Cloudflare.
