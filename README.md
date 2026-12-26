<img src=".github/assets/banner.png" alt="icons" width="100%">

**The icons of QxChat.** 131 of them, drawn for the apps, free to use in yours.

Plain SVG files, nothing to install: they work in any language and any tool.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/sheet-dark.png">
  <img src=".github/assets/sheet-light.png" alt="The 131 icons, one in two shown solid" width="100%">
</picture>

## What is in it

131 icons, 524 SVG files. Each icon comes in four:

| File | For |
|---|---|
| `svg/send.svg` | 20 pixels and up |
| `svg/send-filled.svg` | The same, solid: what is selected |
| `svg/small/send.svg` | 18 pixels and below, with fewer details |
| `svg/small/send-filled.svg` | Small and solid |

When two of them look the same, both files are there: a name always works.

One path on a grid of 24, in `currentColor`: an icon takes the colour of the text around it.

```html
<button style="color: #1D4F91">
  <!-- paste the content of svg/send.svg here -->
</button>
```

An SVG placed in an `<img>` stays black. To give it a colour, paste it in the page as above, or use it as a mask:

```css
.send {
  width: 24px;
  height: 24px;
  background: currentColor;
  mask: url("svg/send.svg") center / contain no-repeat;
}
```

Some point somewhere and must be turned around in a language read from right to left: `send`, `reply`, `forward`, `menu`, `open-elsewhere`, `sign-out`, `back`, `next`.

## Names

`accessibility` · `add` · `admin` · `announce` · `appearance` · `archive` · `at-name` · `attach` · `automatic` · `back` · `backup` · `badges` · `blocked` · `bot` · `box` · `calendar` · `call` · `call-made` · `call-missed` · `call-received` · `camera` · `category` · `chats` · `choice` · `close` · `computer` · `copy` · `dark` · `delete` · `delivered` · `developer` · `devices` · `disk` · `docs` · `done` · `down` · `download` · `drag` · `edit` · `emoji` · `enlarge` · `erase` · `error` · `file` · `fingerprint` · `folder` · `forward` · `grid` · `group` · `group-add` · `hang-up` · `headphones` · `hide` · `history` · `info` · `ker` · `key` · `keyboard` · `light` · `link` · `link-off` · `lock` · `menu` · `mic` · `mic-off` · `moderation` · `more` · `more-vertical` · `network` · `new-message` · `next` · `not-verified` · `notifications` · `notifications-off` · `offline` · `open-elsewhere` · `passphrase` · `pause` · `people` · `permissions` · `person` · `person-add` · `person-remove` · `phone` · `picture` · `pin` · `pin-code` · `play` · `poll` · `privacy` · `pronouns` · `qr` · `react` · `recovery` · `reduce` · `refresh` · `reply` · `report` · `roles` · `room` · `saved` · `scan` · `search` · `send` · `settings` · `share` · `share-screen` · `share-screen-off` · `show` · `sign-out` · `small-window` · `speaker-view` · `speed` · `stop` · `swap` · `timer` · `unfold` · `unread` · `up` · `upload` · `verified` · `video` · `video-off` · `view-once` · `volume` · `waiting` · `warning` · `weak-signal` · `web` · `zoom-in` · `zoom-out`

## Where they come from

We drew every one of them, from circles, lines and rounded boxes. None was traced or converted from another set. The names are in English, one for each meaning.

## Licence

[CC BY 4.0](./LICENSE). Use them, change them, sell what you make with them. Say where they come from:

> Icons by [QxChat](https://github.com/lqxp/icons), CC BY 4.0

The QxChat logo is not part of this set, nor of this licence.

Part of [QxChat](https://github.com/lqxp)
