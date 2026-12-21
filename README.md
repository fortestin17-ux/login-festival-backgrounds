# Login Festival Backgrounds

Standalone festival backgrounds for the sign-in screen: 35 Australian holidays, cultural observances and festivals, each a flat SVG scene on a 1440 x 900 canvas. 

## Contents
- `backgrounds/<id>.svg`: one scene per festival (no animation, no raster images, no text, no external references)
- `backgrounds/themes.json`: manifest with id, number, name, sample 2027 date, tier, lunar flag and palette (primary, secondary, accent, bgDark, bgLight)
- `gallery.html`: contact sheet of every scene (open in a browser)

## Finish
Each scene includes a baked sky gradient and glow, a soft paper-cut edge shadow, fine paper grain and a gentle vignette.

## Using the scenes
Use as a full-page background with `background-size: cover`, anchored `center bottom` (each SVG already sets `preserveAspectRatio="xMidYMax slice"`). The middle of the canvas (x 520 to 920) is kept clear for the login card. Pick the scene by date, or by id (for example from a `?theme=` parameter). `lunar: true` themes follow a lunar or movable calendar, so their date changes each year.

## Themes
| # | Festival | id | Sample date (2027) |
|---|---|---|---|
| 1 | New Year's Day | `new-years-day` | Fri 1 Jan 2027 |
| 2 | Australia Day | `australia-day` | Tue 26 Jan 2027 |
| 3 | Lunar New Year | `lunar-new-year` | Sat 6 Feb 2027 |
| 4 | Harmony Week | `harmony-week` | Mon 15 - Sun 21 Mar 2027 (Harmony Day Sun 21 Mar) |
| 5 | Easter | `easter` | Good Friday 26 Mar – Easter Mon 29 Mar 2027 |
| 6 | Anzac Day | `anzac-day` | Sun 25 Apr 2027 |
| 7 | NAIDOC Week | `naidoc-week` | Sun 4 - Sun 11 Jul 2027 |
| 8 | Christmas Day | `christmas-day` | Sat 25 Dec 2027 |
| 9 | Holi | `holi` | Mon 22 Mar 2027 |
| 10 | Eid al-Fitr (with Ramadan) | `eid-al-fitr` | About Wed 10 Mar 2027 |
| 11 | Eid al-Adha | `eid-al-adha` | About Sun 16 May 2027 |
| 12 | National Reconciliation Week | `national-reconciliation-week` | Thu 27 May - Thu 3 Jun 2027 |
| 13 | Western Australia Day | `western-australia-day` | Mon 7 Jun 2027 |
| 14 | King's Birthday | `kings-birthday` | Mon 14 Jun 2027 (most states; WA and QLD differ) |
| 15 | Labour Day / Eight Hours Day | `labour-day` | Mon 8 Mar 2027 (VIC); varies by state |
| 16 | Mid-Autumn Festival | `mid-autumn-festival` | Wed 15 Sep 2027 |
| 17 | Melbourne Cup Day | `melbourne-cup-day` | Tue 2 Nov 2027 |
| 18 | Diwali | `diwali` | Fri 29 Oct 2027 |
| 19 | Remembrance Day | `remembrance-day` | Thu 11 Nov 2027 |
| 20 | Boxing Day | `boxing-day` | Sun 26 Dec 2027 |
| 21 | Sydney Gay and Lesbian Mardi Gras | `mardi-gras` | 12 Feb - 7 Mar 2027 (parade Sat 6 Mar) |
| 22 | Vivid Sydney | `vivid-sydney` | 28 May - 19 Jun 2027 |
| 23 | Adelaide Fringe | `adelaide-fringe` | 19 Feb - 21 Mar 2027 |
| 24 | Floriade | `floriade` | Sep - Oct 2027 (dates to be confirmed) |
| 25 | National Multicultural Festival | `national-multicultural-festival` | 5 - 7 Feb 2027 |
| 26 | Brisbane Festival | `brisbane-festival` | 3 - 25 Sep 2027 (Riverfire 4 Sep) |
| 27 | Sydney Festival | `sydney-festival` | 7 - 25 Jan 2027 |
| 28 | WOMADelaide | `womadelaide` | 5 - 8 Mar 2027 |
| 29 | Mother's Day | `mothers-day` | Sun 9 May 2027 |
| 30 | Father's Day | `fathers-day` | Sun 5 Sep 2027 |
| 31 | Songkran (Thai New Year) | `songkran` | Tue 13 - Thu 15 Apr 2027 |
| 32 | Onam | `onam` | Sun 12 Sep 2027 (Thiruvonam) |
| 33 | Antipodes Greek Festival | `greek-festival` | Mar 2027 (dates to be confirmed) |
| 34 | AFL Grand Final | `afl-grand-final` | Sat 25 Sep 2027 (expected) |
| 35 | New Year's Eve | `new-years-eve` | Fri 31 Dec 2027 |

## Notes
- Dates in `themes.json` are 2027 samples; there is no per-year date calculation.
- All illustrations are original; no festival logos, posters or artwork are used.
