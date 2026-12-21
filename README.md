# realusman.com

Personal site of Usman Zahid. Built with Astro and Bun.

Based on [Twoism](https://github.com/esafev/twoism) by Vlad Esafev (MIT).

## Run

```sh
bun install
bun run dev     # local site
bun run build   # type check + static build into dist/
```

## Edit

- Name, description, links, site URL: `src/consts.ts`
- Home page intro: `src/content/intro.mdx`
- Notes: `src/content/notes`
- Colors and type: `src/styles/global.css`

## Scripts

```sh
bun run note:create "Title" "Description"   # new draft note (published: false)
bun run portrait:create photo.png           # dithered portrait into public/; needs a transparent PNG off macOS
bun run image:dither photo.jpg              # dithered light/dark image for a note
```
