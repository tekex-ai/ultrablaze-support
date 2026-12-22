# UltraBlaze support

Help, bug reports and ideas for **UltraBlaze**, the Garmin Connect IQ watch face where an anime-style athlete powers up when you work out.

- 🐞 **Found a bug?** [Report it](../../issues/new?template=bug_report.yml)
- 💡 **Have an idea?** [Suggest it](../../issues/new?template=idea.yml)
- ✉️ **Rather not use GitHub?** Email **tekex.ai@gmail.com**
- 🔒 [Privacy policy](privacy.md)

Issues here are **public**. Please don't post personal or health details you'd rather keep private; email them instead. We read every message and usually reply within a few days.

**Price:** UltraBlaze is free during launch, with every character and setting included. It will become a paid app later. When it does, Garmin may ask you to buy it to keep using it. If something doesn't work on your watch, email us: we'd like to fix it.

## Setting up the face
- **On the watch:** open the watch face menu (on most watches, hold the menu button and choose **Watch Face**), select **UltraBlaze**, then choose **Customize** to pick the character, difficulty and data fields, and where the date goes (bottom, top left, top, or off). By default the date sits along the bottom edge and the difficulty word sits at the top. With the distance and damage bars switched on, the date always sits at the top and the word at the bottom.
- **On your phone:** Garmin Connect IQ app → *My Device* → *UltraBlaze* → *Settings*.

## FAQ
**A data field shows `--`.**
Your watch doesn't share that value with watch faces (for example, some models have no Training Status or Pulse Ox for faces), or it hasn't measured it yet.

**My workout isn't showing yet.**
The face reads your activity history a little after it wakes. Give it a few minutes after saving a workout.

**How does the power-up work?**
Workouts power up the character, in your sport's color, up to level 5. Your running, cycling and swimming over the last 7 days fill the distance bar, and each fifth of the bar is one level. The difficulty decides how far a full bar is:
- **Custom:** your own distance, at least 5 mi or 8 km (a mile per level); 10 mi or 16 km if you leave it at 0. Every sport's distance counts the same. Set it under *Custom distance*: on the watch it is one screen with three digits. Up and down change the lit digit, start moves to the next one and saves after the last, back goes back a digit. On a touch watch you can also swipe a digit, or tap it to pick it. The line under the digits says what your number means.
- **Hard:** a marathon of running (26.2 mi), or 100 mi of cycling, or 10 km of swimming.
- **Ultra:** 50 mi of running, or 200 mi of cycling, or 20 km of swimming. One day that fills the Ultra bar by itself holds the top level for a week.

Walks and hikes count as running in every mode. In Hard and Ultra, rest days take the level down by one every two days. A short workout keeps the level you had the day before for two more days, once; after that the level goes down as usual until a workout fills the bar to it again. A workout that fills the bar further lifts the level to what the bar says. A workout without distance (strength, golf and so on) adds one level on the day.

With no recent workouts (level 0) the athlete stands on a small moon under a band of faint stars. The higher the level, the hotter and brighter the aura burns: taller flames, and at level 5 a lit sphere and brighter shafts of light.

While the character is powered up, small two-tone embers climb from the aura, more of them at higher levels, and the stars round the edge twinkle a little more often. They move once a second, only while you look at the watch, so they cost no battery.

**How do I unlock the other characters?**
Tom Tempo is there from the start. Trisha Threshold, Debbie Dash and Beast VO2 unlock after 25, 75 and 150 miles, counted from the day you install the face. Cycling and swimming count too, scaled to running (100 mi of cycling or 10 km of swimming count as a marathon), and walks and hikes count as running. The Customize menu shows how far each character still is.

**How do I earn stars?**
A workout earns the best star its distance reaches, and what is left of the distance earns again. The star's color says how far:

| Star | Run | Ride | Swim |
|---|---|---|---|
| Teal | 1 mile | 5K | 250 m |
| Bronze | 5K | 20K | 750 m |
| Silver | 10K | 40K | 1.5K |
| Gold | Half marathon | 90K | 1.9K |
| Purple | Marathon | 180K | 3.8K |
| Ultra (white-hot in a purple ring) | Two marathons (84K) | 360K | 7.6K |

- A 5.2 mi run earns a bronze for the first 5K and two teal for the 2 miles left. A half marathon is one gold.
- A workout within 1% of a distance counts: a 5K your watch measures as 4.97 km is a bronze.
- Walks and hikes go by the run column, so a 1-mile walk is a teal and a 5K walk a bronze. A multisport workout goes by the ride column.
- Every workout still counts toward the power-up and the characters, star or not.

Stars stay for as long as the face stays on the watch (see "Why did my stars or unlock progress start again?" below). A new star, or a newly unlocked character, is announced by a banner on the first three power-ups after it lands (a wrist raise or a touch-and-hold). The banner names the workout that earned it.

**What is star dust?**
What a workout has left under the first star (less than a mile of running, 5K of riding or 250 m of swimming) isn't lost: it goes into a jar shared by all your sports. When the jar is full, it becomes a teal star. When a workout falls just short of its next star, the jar tops it up and spends what that takes: a 4.8 km run with a little dust in the jar earns a bronze instead of two teal. The banner then says STAR DUST. The last page of the card shows how much star dust you have collected.

**What does holding the watch face do?**
On a touch watch, touch and hold the face: the character powers up, then a card appears. It has five pages. Hold the right half for the next page, hold the left half to go back, and hold past either end to close it. Small dots at the bottom show which page you are on. The card stays up for 10 seconds after your last hold.
1. **Stars and records:** how many stars of each color, the last star you earned, your longest run, ride and swim, and your best week.
2. **Power:** your level, how many rest days it holds, how far the next level is, your last 7 days against the full bar, and the mode.
3. **Damage:** the damage level (see below) and how much more damage until the next one.
4. **Characters:** how many you have unlocked, and the next one with a progress bar. Every mile of any workout counts.
5. **Stars by distance:** the table of what earns each star, and the star dust you have collected.

Holding a data field opens that field's Garmin screen.

**Why did my stars or unlock progress start again?**
Stars and the distance counted for unlocks are kept on the watch, with the face. A watch face can't read your lifetime totals from Garmin, so if you delete the face from the watch, or move to a new watch, both start again from your last 7 days.

**Why does the character look beaten up?**
That's your Body Battery. Damage is 100 minus your Body Battery. The damage level goes from 1 to 4: FRESH, SCUFFED, BATTERED and WRECKED. The character's look changes at damage 25, 50 and 75. Rest and sleep heal it. The Damage page on the card shows how much more damage until the next level.

## What's new
See the [changelog](CHANGELOG.md).

---
Garmin, Connect IQ and Body Battery are trademarks of Garmin Ltd. or its subsidiaries. UltraBlaze is an independent app and is not affiliated with or endorsed by Garmin.
