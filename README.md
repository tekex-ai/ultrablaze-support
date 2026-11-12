# Go Ultra! support

Help, bug reports and ideas for **Go Ultra!**, the Garmin Connect IQ watch face where an anime-style athlete powers up when you work out.

- 🐞 **Found a bug?** [Report it](../../issues/new?template=bug_report.yml)
- 💡 **Have an idea?** [Suggest it](../../issues/new?template=idea.yml)
- ✉️ **Rather not use GitHub?** Email **tekex.ai@gmail.com**
- 🔒 [Privacy policy](privacy.md)

Issues here are **public**. Please don't post personal or health details you'd rather keep private; email them instead.

## Setting up the face
- **On the watch:** hold the watch face (or press and hold the menu button), then choose **Customize** to pick the character, difficulty and data fields, and where the date goes (top left, top, or off).
- **On your phone:** Garmin Connect IQ app → *My Device* → *Go Ultra!* → *Settings*.

## FAQ
**A data field shows `--`.**
Your watch doesn't share that value with watch faces (for example, some models have no Training Status or Pulse Ox for faces), or it hasn't measured it yet.

**My workout isn't showing yet.**
The face reads your activity history a little after it wakes. Give it a few minutes after saving a workout.

**How does the power-up work?**
Workouts power up the character, in your sport's color, up to level 5. Your running, cycling and swimming over the last 7 days fill the distance bar, and each fifth of the bar is one level. The difficulty decides how far a full bar is:
- **Custom:** your own distance. Set it under *Custom distance* (10 mi or 16 km if you leave it at 0). Every sport's distance counts the same.
- **Hard:** a marathon of running (26.2 mi), or 100 mi of cycling, or 10 km of swimming.
- **Ultra:** 50 mi of running, or 200 mi of cycling, or 20 km of swimming. One day that fills the Ultra bar by itself holds the top level for a week.

In Hard and Ultra, walks and hikes count half, and rest days take the level down by one every two days. A short workout keeps the level you had the day before for two more days, once; after that the level goes down as usual until a workout fills the bar to it again. A workout that fills the bar further lifts the level to what the bar says. A workout without distance (strength, golf and so on) adds one level on the day.

**How do I unlock the other characters?**
Tom Tempo is there from the start. Trisha Threshold, Debbie Dash and Beast VO2 unlock after 25, 75 and 150 miles, counted from the day you install the face. Cycling and swimming count too, scaled to running (100 mi of cycling or 10 km of swimming count as a marathon), and walks and hikes count half. The Customize menu shows how far each character still is.

**How do I earn stars?**
One workout, one star. The star's color says how long the workout was:

| Star | Run | Ride | Swim |
|---|---|---|---|
| Bronze | 5K | 20K | 750 m |
| Silver | 10K | 40K | 1.5K |
| Gold | Half marathon | 90K | 1.9K |
| Purple | Marathon | 180K | 3.8K |
| Ultra (purple with a ring) | 50K or more | 300K or more | 10K or more |

A workout earns the best star its distance reaches (a half marathon is one gold, not a gold and a silver). Walks and hikes count half, so a 10K walk is a bronze. Shorter workouts earn no star, and still count toward the power-up and the characters. Stars never go away.

**What does holding the watch face do?**
On a touch watch, touch and hold the face: the character powers up, then a card shows your stars, the next character and your records. Hold the right side of the card for your power level (how long it holds and how far the next level is), and again for the star table; hold the left side to go back. Holding a data field opens that field's Garmin screen.

**Why did my stars or unlock progress start again?**
Stars and the distance counted for unlocks are kept on the watch, with the face. A watch face can't read your lifetime totals from Garmin, so if you delete the face from the watch, or move to a new watch, both start again from your last 7 days.

**Why does the character look beaten up?**
That's your Body Battery: the lower it is, the more worn out the character looks.

## What's new
See the [changelog](CHANGELOG.md).

---
Garmin, Connect IQ and Body Battery are trademarks of Garmin Ltd. or its subsidiaries. Go Ultra! is an independent app and is not affiliated with or endorsed by Garmin.
