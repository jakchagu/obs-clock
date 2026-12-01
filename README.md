# obs-clock

Small, self-contained pages for OBS Studio browser sources. No libraries, no tracking, no network calls once loaded.

Live at **https://jakchagu.github.io/obs-clock/**

| Page | What it is |
|---|---|
| [`clock.html`](https://jakchagu.github.io/obs-clock/clock.html) | A live clock for any time zone |
| [`tz-setup.html`](https://jakchagu.github.io/obs-clock/tz-setup.html) | Time zone reference: live time and the `tz=` value for common zones |

## Clock

1. In OBS, add a **Browser** source.
2. Set the URL to `https://jakchagu.github.io/obs-clock/clock.html?tz=US/Central` (change `tz=` to your zone; see `tz-setup.html`).
3. Set Width 733, Height 176 (or whatever fits your layout).
4. Style it in the **Custom CSS** box, for example:

   ```css
   :root { --font: Arial, sans-serif; --size: 64px; --weight: 400; --color: #45F5E6; --shadow: none; }
   ```

### URL options (all optional; a URL option wins over the CSS box)

| Option | Example | Default |
|---|---|---|
| `tz` | `US/Eastern`, `Europe/London`, `Asia/Singapore` | the computer's zone |
| `format` | `h:mm A`, `HH:mm`, `ddd h:mm A` | `h:mm A` |
| `zones` | `US/Central\|CT,GB\|UK` (several clocks, zone\|label) | none |
| `label` | `CT` | none |
| `date` | `dddd, MMMM D` (second line) | none |
| `font`, `size`, `weight`, `color` | `Arial`, `64`, `400`, `45F5E6` | Segoe UI, 96, 600, white |
| `shadow` | `0` none, `1` soft, `2` outline | soft |
| `align` | `right`, `left`, `center` | `right` |
| `pad`, `bg` | `12`, `00000080` | 0, transparent |
| `blink` | `1` blinks the colon | off |

Format tokens: `YYYY YY MMMM MMM MM M DD D dddd ddd HH H hh h mm m ss s A a ZZ`; text in `[brackets]` prints as is.

Short zone names that work: `US/Eastern`, `US/Central`, `US/Mountain`, `US/Pacific`, `GB`, `Eire`, `CET`, `IST`, `Singapore`, `Hongkong`, `PRC`, `Japan`, `ROK`, `Australia/ACT`, `Australia/West`, `NZ`. Any name from the TZ identifier column of [Wikipedia's list of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (`America/Chicago`, `Europe/Berlin`, ...) also works. Avoid `EST`/`CST`-style abbreviations: they don't follow daylight saving.

## Time zone reference

Browser source URL `https://jakchagu.github.io/obs-clock/tz-setup.html` at 1920x1080. Shows each common zone's current time, its label and the `tz=` value to use in the clock URL, with step-by-step instructions. Add `?source=` and your clock source's name (e.g. `?source=Clock`) so the steps name it.

## Updating

OBS caches pages. After a page here changes, open the source's Properties and click **Refresh cache of current page**.
