# personal-site-hugo

Source for my personal website, [obinnangini.com](https://obinnangini.com). It's built with [Hugo](https://gohugo.io/) and the [hugo-profile](https://github.com/gurusabarish/hugo-profile) theme, and deployed to GitHub Pages by a GitHub Actions workflow on every push to `main`.

## Running locally

### Prerequisites

- **Hugo (extended edition)**: see the [installation guide](https://gohugo.io/installation/). There are platform-specific instructions for [Windows](https://gohugo.io/installation/windows/), [macOS](https://gohugo.io/installation/macos/) and [Linux](https://gohugo.io/installation/linux/). CI uses Hugo `0.152.2`.
- **Git**: the theme is included as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

### Steps

```sh
# Clone the repo and the theme submodule
git clone --recurse-submodules <repo-url>
cd personal-site-hugo

# If you already cloned without submodules:
git submodule update --init --recursive

# Start the dev server with live reload
hugo server
```

Then open <http://localhost:1313>.

To produce a production build in `public/`, run:

```sh
hugo --gc --minify
```

## Useful links

- [Hugo quick start](https://gohugo.io/getting-started/quick-start/)
- [`hugo server` command reference](https://gohugo.io/commands/hugo_server/)
- [Hugo configuration docs](https://gohugo.io/getting-started/configuration/)
- [hugo-profile theme docs](https://github.com/gurusabarish/hugo-profile)
- [Hosting Hugo on GitHub Pages](https://gohugo.io/hosting-and-deployment/hosting-on-github/)
