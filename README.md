# Home

A private family screen for two phones: live weather, calendars and an island.

It runs on Cloudflare Workers. Cloudflare puts each new version live when this repository changes.

Never put passphrases or calendar links in this repository. They belong in Cloudflare, under the Worker's **Settings**, **Variables and Secrets**, as type **Secret**:

| Name | What it is |
|---|---|
| `PASS_ME` | Adam's passphrase, 14 characters or more |
| `PASS_PARTNER` | Sarah's passphrase, different from Adam's |
| `CAL_SHARED` | The shared calendar's "Secret address in iCal format" |
| `CAL_ME` | Optional: Adam's own calendar, same kind of address |
| `CAL_PARTNER` | Optional: Sarah's own calendar, same kind of address |

Weather data by [Open-Meteo.com](https://open-meteo.com/). Calendar reading uses [ical.js](https://github.com/kewisch/ical.js) (MPL-2.0).
