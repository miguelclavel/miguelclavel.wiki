A page can be completely correct and still feel flat. The gap between flat and expensive is usually a few small moments where the page notices you're there. These three are on [miguelclavel.com](https://miguelclavel.com/?utm_source=github&utm_medium=wiki). Each comes with the exact prompt: copy it as it is and paste it into Claude or any AI coding tool.

**The full set lives in [interaction-recipes](https://github.com/miguelclavel/interaction-recipes):** ten recipes with recordings, and [live demos](https://miguelclavel.github.io/interaction-recipes/) of these three. The footer game has its own repo, [pixel-run-game](https://github.com/miguelclavel/pixel-run-game).

## A name where every letter reacts on its own

I wanted the first thing you touch on the page to feel alive, without turning my own name into a toy. So the rule was simple: react to the exact letter under your mouse, never the whole word.

Each of the 12 letters in "Miguel Clavel" gets its own animation, and neighbours never share one. One squashes like jello. One tips over and swings back. One drops, then springs up past where it started. One flips right over in 3D. The rest shiver, pop, hop, or slide. Eight in total.

**The bit I had to fix by hand:** they kept firing while the name was shrinking up into the header on scroll, which looked broken. One check stops a letter animating once the name starts moving.

```text
Split this heading into individual letters, each in its own element. Write eight short hover animations: a squash and stretch, a tip over that swings back, a drop and spring up, a 3D flip, a sideways slide, a shiver, a scale pop, and a hop. Cycle them across the letters so neighbours never match. Each runs between half a second and two seconds, and plays only when the mouse enters that one letter. Give each a sensible transform origin. Turn it all off for reduced motion.
```

## A pixel trail behind the hero

The space around my name was dead space. I wanted it to answer you without competing with the words on top of it.

So it's a grid, not a cursor. The page is split into 102 columns of small squares. Your pointer charges up whichever squares it passes near, and each one remembers the brightest it's ever been. That single rule is what makes the trail hold its shape instead of flickering out behind you. The brightest squares paint in the page's own colour, white on dark and near black on light. The dimmer ones scatter into colour around the edges.

**What I got wrong twice:** squares kept lighting up underneath my name. I blocked the charge where the text sits and they still lit up, because the radius reaches in from outside it. The fix was to stop drawing there at all, not to stop charging.

```text
Add a full width canvas behind my hero, split into a grid about 100 columns wide. As the pointer moves, raise an energy value on every cell within 60 pixels of it, and let each cell keep the highest energy it has reached rather than following the pointer back down. Fade energy slowly, twice as fast once the pointer has been still for half a second. Draw the highest energy cells as solid squares in the page text colour and lower ones in random accent colours, skipping the faintest. Never draw over the rectangle where my hero text sits.
```

## A line that bends toward your cursor

Get close and it leans to you. Move away and it wobbles back like a plucked string. Nobody needs this. That's sort of the point.

The line isn't really a line. It's a curve with a single control point, and that control point is your cursor. Move sideways and it slides with you. Move closer and it pushes further out, so the bend gets deeper. One point doing two jobs.

What makes it feel real is the letting go. It doesn't snap flat. It overshoots, comes back, overshoots less, and settles. Each bounce keeps 86 percent of the one before it, which is roughly what a real piece of string does. And there's no invisible box over the line catching your mouse: a box would sit on top of the links next to it and eat the clicks.

```text
Draw a flat horizontal line as an SVG quadratic curve with one control point in the middle. Listen for mouse movement on the whole page, with no overlay element over the line. When the pointer comes within about 100 pixels vertically and inside the line's width, move the control point to the pointer's horizontal position and push it toward the pointer vertically. When the pointer leaves, spring the line back with a decaying oscillation, keeping about 86 percent of the amplitude each bounce, until it settles flat.
```

If you build one of these, send it to me. I'd genuinely like to see it.
