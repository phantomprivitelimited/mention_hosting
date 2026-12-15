# Mention.hosting

Static site: `index.html` is the whole website (no build step, no dependencies).

## Deploy on Vercel
1. Put this folder in a GitHub repo, then in Vercel choose Add New > Project > import the repo.
   Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.
   (Or from this folder run: `npx vercel --prod`.)
2. Add your domain in Project Settings > Domains.

## Editing
- Minecraft plans: the `MC` array in the script.
- Real customer reviews: the `REVIEWS` array, e.g. `{name:"Name",rating:5,text:"..."}`.
- Discord links: search for `discord.gg`.
