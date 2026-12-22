# Fun CMD Commands

Run these in Windows CMD. Press `Ctrl + C` to stop an animation.

```cmd
color 2
curl ascii.live/forrest
curl ascii.live/earth
```

`color 2` = green text, `color a` = bright green, `color` on its own = back to default.

## More animations

| Command | What it shows |
| --- | --- |
| `curl ascii.live/matrix` | Matrix code rain, best with `color 2` |
| `curl ascii.live/hacker` | Fake hacking screen that ends in "ACCESS GRANTED" |
| `curl ascii.live/bangladesh` | Simple map of Bangladesh |
| `curl ascii.live/donut` | Spinning donut |
| `curl ascii.live/duck-race` | Duck race in color |
| `curl ascii.live/winupdate` | Fake Windows Update, good for a prank |

Full list: `curl ascii.live/list`

## Other ideas

| Command | What it does |
| --- | --- |
| `curl "wttr.in/Dhaka?0m"` | Current weather in Dhaka |
| `curl https://icanhazdadjoke.com` | Random joke |
| `curl qrenco.de/https://github.com` | QR code for any link |
| `tree C:\` | "Hacker" look with no internet needed |
| `telnet towel.blinkenlights.nl` | Star Wars as an ASCII movie (turn on Telnet Client in Windows Features first) |

## One-line mini show

Each animation plays for 8 seconds, then the color goes back to default.

```cmd
color 2 & curl -sm 8 ascii.live/forrest & curl -sm 8 ascii.live/earth & curl -sm 8 ascii.live/matrix & color
```

## If something doesn't work

- In PowerShell, type `curl.exe` instead of `curl`. `color` only works in CMD.
- If text or boxes look broken, run `chcp 65001` first.
