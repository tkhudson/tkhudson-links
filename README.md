# Ty Hudson — Links

A free, static link-in-bio page for Ty Hudson. Plain HTML and CSS, no backend, no tracking, and no paid services.

Built from [LittleLink](https://github.com/sethcottle/littlelink) (MIT). The original license is in [`LICENSE.md`](LICENSE.md).

## Local preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000.

## Links

Edit the buttons in [`index.html`](index.html). Each live link opens in a new tab.

LittleLink does not ship a Rumble brand button, so the Rumble link uses LittleLink's generic button style and points to `https://rumble.com/c/Persevus`.

## Theme

`index.html` uses LittleLink's `theme-auto` class, which follows the visitor's `prefers-color-scheme`. Switch the `<html>` class to `theme-dark` or `theme-light` to force a theme.
