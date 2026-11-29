# Lunar Phases

An interactive, single-page explanation of the lunar cycle: why the Moon has phases, and how the Sun, Earth and Moon are positioned in each one.

**Live page: https://elkaszcz.github.io/lunar-phases/**

## What's inside

### Phases tab
- Top view of the Moon orbiting Earth, with sunlight coming from the left. The Moon's sunlit half always faces the Sun, and a blue arc marks the half that faces Earth (what we can see).
- The Moon as seen from Earth, with phase name, illumination, approximate rise/set times and when it's best seen.
- Northern/Southern Hemisphere view, play/pause, speed control and a slider over the 29.5-day cycle.
- A table of all eight phases and a set of key ideas (phases are not Earth's shadow, tidal locking, why there's no eclipse every month).

### Around the Sun tab (advanced)
- Earth orbiting the Sun with month labels, and the Moon orbiting Earth, seen with the stars fixed.
- **Go to date:** pick any date between 1900 and 2100 (or press *Today*) to see the real Moon phase and the real positions on that day. *Previous/Next full Moon* and *Previous/Next new Moon* jump to the first day the page labels that phase.
- A close-up showing why new Moon to new Moon takes 29.5 days (synodic month) while one turn against the stars takes only 27.3 days (sidereal month).
- A Moon-distance slider from ×1 (true scale) to ×60, showing that the Moon's real path around the Sun never loops.

### Seasons tab
- Earth's orbit seen from slightly above: the axis is tilted 23.4° and points the same way all year, with faint Earths marking the equinoxes and solstices.
- A side view of how sunlight meets Earth on the chosen date. The axis leans toward or away from the Sun, and the chosen latitude is split into its day and night parts.
- The season in each hemisphere, plus day length, noon Sun height, average sunlight (W/m²), the latitude where the Sun is overhead, and the Earth–Sun distance.
- Day length through the year for the chosen latitude and the opposite one. Click or drag on the chart to pick a date.
- A beam diagram showing how a low Sun spreads the same sunlight over more ground.
- Latitude slider, play/pause, speed (1 to 40 days per second), and buttons that jump to the equinoxes and solstices of the current year.

### Eclipses tab
- A side view of the Sun, Moon and Earth with the umbra, penumbra and antumbra, next to what the eclipse looks like from Earth: the Moon crossing the Sun (with the corona during totality), or the Moon crossing Earth's shadow and turning red.
- Switch between solar and lunar eclipses, use the presets (total, annular, partial, penumbral), or set the miss distance and the Moon's distance yourself. The Sun's and Moon's apparent sizes and Earth's shadow are to scale.
- An eclipse-season chart for any year from 1900 to 2100. It plots the Moon's angle above or below Earth's orbital plane, with new and full Moons, eclipses and the shaded eclipse seasons.
- A list of that year's eclipses with type, local time, magnitude or duration, computed with Meeus's eclipse algorithm (ch. 54). Click one to replay it in the simulator.

### Eclipses around the Sun tab (advanced)
- The "Around the Sun" top view, with eclipses added. The Moon's orbit around Earth is drawn solid where it is above Earth's orbital plane and dashed where it is below. The line of nodes, where the two orbits cross, keeps almost the same direction all year.
- Eclipse seasons are shaded on Earth's orbit, where the line of nodes points at the Sun, and the year's real eclipses are marked there. Earth gets a ring and the eclipse is named while one is happening.
- A side view across the Sun–Earth line, with heights exaggerated ×11. It shows the Moon's tilted orbit, the nodes, the solar eclipse zone and Earth's shadow, so you can see whether a new or full Moon will hit or miss.
- Two small "Seen from Earth" views, side by side:
  - **The Sun**, from the place of greatest eclipse. The Moon slides across the Sun during a solar eclipse (partial, annular or total, with the corona) and misses it at other new Moons.
  - **The Moon**, with Earth's shadow (umbra and penumbra) to scale. The Moon passes through the shadow and turns red during a lunar eclipse, or passes above or below it at other full Moons.
- The date, Moon phase, the Moon's height above or below the plane, how far the Sun is from the nearest node, and the next eclipse.
- Play/pause, speed, a date picker, *Today*, *Previous/Next eclipse* and *+173.3 days* (to the next eclipse season).

### Languages
English and Polish. Switch with the flags in the top-right corner. The choice is remembered.

## Accuracy

Positions on the *Around the Sun* tab use the low-precision formulas from Jean Meeus, *Astronomical Algorithms* (ch. 25 and 48). Phase timing is accurate to within about an hour. Eclipses on the *Eclipses* tab use Meeus ch. 54, and times of greatest eclipse are good to a few minutes. Very faint penumbral lunar eclipses right at the threshold can be missed. Sizes and distances in the drawings are not to scale, as noted on the page.

## Running locally

Everything is in one self-contained file with no dependencies or build step. Open `index.html` in any modern browser.
