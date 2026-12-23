# Nerdz XP

A template for [NERDZ](https://github.com/nerdzeu/nerdz.eu) in the style of the Windows XP desktop
("Luna"): posts and panels are windows with a blue title bar, the navigation is the taskbar at
the bottom of the screen with the Start button, the Start menu and the notification area (with
the counters and a clock), the side columns of home and search are the task panes of the
Explorer, notifications and notices are yellow balloons, and behind it all a sky over a green
hill. Everything is drawn in CSS: no images, no logos, no wallpaper photo.
It is responsive: one column on phones, three on wide screens.

It keeps every hook the core and the shared JavaScript depend on (ids, classes, `data-*`
attributes), the same ones as
[nerdz-template-minimal](https://github.com/nerdzeu/nerdz-template-minimal),
[nerdz-template-black](https://github.com/nerdzeu/nerdz-template-black) and
[nerdz-template-metro](https://github.com/nerdzeu/nerdz-template-metro), so it works with an
unmodified nerdz.eu.

## Install

The template lives in `tpl/<number>/` of nerdz.eu (for example as a `tpl/4` submodule). Once
it is there, users pick it in *Settings → Themes*.

## Appearance

Chosen in *Settings → Themes* and stored with the user's template variables (`N.tplVars`), so
they follow the user from browser to browser; a copy in `localStorage` applies them before the
page is drawn:

| Setting | Values |
| --- | --- |
| color scheme | `blue` (default), `olive` (Olive Green), `silver`, `classic` (grey, square, in relief, on a plain desktop) |
| compact mode | about 20% less padding, margin and gap (the `--sp` CSS variable) |
| browser notifications | system notifications, with Web Push when the server has it |

The colours of every scheme are tokens at the top of `css/xp.css`.

## Layout

| Path | What |
| --- | --- |
| `base/` | pages named like the PHP script that renders them (`base/faq.html` for `/faq.php`) plus header (the taskbar and the Start menu) and footer |
| `home/`, `profile/`, `project/` | layouts, post lists and comments of those pages |
| `pm/`, `preferences/`, `search/` | private messages, settings fragments loaded over AJAX, search |
| `application/`, `oauth2/` | OAuth2 applications and the consent page |
| `common/` | pieces included by other templates (composer, login form, side links) |
| `css/xp.css` | the whole stylesheet: design tokens (the colour schemes) at the top, responsive rules at the end |
| `js/xp.js` | colour scheme, Start menu, clock, mobile drawer and toggles, counters, browser notifications |
| `js/*.js` | page scripts shared with Minimal, Black and Metro |
| `langs/` | template strings (`json/default.json`) and the long pages (information, formatting guide, reset email) |
| `template.values` | which CSS and JS each page loads (JSON with comments) |

## Checks

The CI runs `ci/check.sh`, and so can you:

```sh
npm ci
ci/check.sh          # everything (Docker and Chrome or Chromium needed)
ci/check.sh lint     # only stylelint, eslint and the template.values check
ci/check.sh site     # only the stack, render, PHP log and HTML checks
```

`ci/check.sh` runs, failing on the first problem:

1. **stylelint** on the CSS and **eslint** on the JavaScript (the vendored jQuery plugins are skipped);
2. a **template.values** check: it parses, every file it names exists, every string the JS
   reads is listed;
3. a throwaway **stack** (`ci/stack.sh`): nerdz.eu cloned from GitHub, dependencies from
   its `composer.lock`, the schema from nerdzeu/docker plus `ci/seed.sql`, PHP in the production
   image behind Caddy for TLS. The template is served as template 1 to the test user and as
   template 0 to guests;
4. **render** (`ci/render.mjs`): every page, as a guest and as the test user, at 1440px and 360px.
   It fails on HTTP errors, JavaScript or console errors, horizontal overflow and broken
   interactions (comments, notifications, mobile drawer, PMs, settings tabs, the Start menu,
   every colour scheme, and that the server stores it);
5. the **PHP error log** must stay empty: no error, warning or deprecation (a missing template,
   variable or language string ends up there);
6. **html-validate** on the HTML the server sent, including the fragments loaded over AJAX;
7. **Lighthouse** (`ci/lighthouserc.cjs`): performance at least 90, accessibility and best
   practices 100, CLS at most 0.1; SEO 100 on guest pages and 90 on logged-in ones. The audit of
   the image sizes is skipped: the captcha of the sign-up page is an image of the core, 90×30,
   too small for the screen of a phone whatever the template.

Screenshots, the validated HTML and the Lighthouse reports end up in `.ci-out/`.

Useful settings: `NERDZ_SRC=/path/to/nerdz.eu` tests against a local checkout instead of a
clone, `NERDZ_REF` picks the branch to clone, `KEEP_STACK=1` leaves the stack running
(then `ci/stack.sh down`). The stack listens on ports 55432, 58080 and 58443; see the top of
`ci/stack.sh` to change them. On Apple Silicon, pull the PHP image for amd64 first:
`docker pull --platform linux/amd64 nerdzeu/docker-php:1.3.0`.

Windows and Windows XP are trademarks of Microsoft; this template only recalls the look of that
desktop, with nothing taken from it.

## License

AGPL-3.0, like NERDZ: see `LICENSE`.
