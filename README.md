# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
A problem that wasted a lot of my time, because I was misled about the cause, was why the kick wasn't working. The map had a donut, and after I finished the kicking code I naturally tested it by kicking it, but nothing happened. When I continued to be stubborn and pushed it against the wall, it finally got kicked and promptly exploded. However, from every other angle the kick did not connect except the right side, and I was left standing there flailing my legs as the donut mocked my incompetence. In code terms, OnTriggerEnter2D in my KickAttack script was never being called for the donut, so Kickable.Kick() never ran.

My first theory was that the kick box was too small. And reading my scene's values, and by looking at the green collider outlines in the Scene view and the Transform in the Inspector, I found the real reason. I had typed the offsets into the Y position instead of X. Both KickLeft and KickRight sat at X = 1.56 on the right side of the cat, one above and one below, and neither was low enough to touch items on the floor. I fixed it by setting KickRight's X to 0.9 and KickLeft's X to -0.9, lowering both to Y = -0.4, embiggening their Box Collider 2D triggers, and raising _lifetime from 0.1 to 0.4 so the kick feels less unresponsive. Next time, I'll check my colliders in the Scene view as soon as something doesn't connect :)

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
This is great! I'm not immediately noticing any big bugs and everything from the checklist seems to be present. There was a bug I got where I wasn't able to jump, but it happened once and never again so I'm sure it's fine.

#### Report 2
you did really great here! you even did a lot of the things for milestone 2 as well which is sick. i think the one thing i would say is just to be careful about how difficult it is to move around your space. it can be kinda difficult to get to certain checklist items because the shelves and ground items make it tight to move. this is the most ultimate nitpick of all time though, it's really great.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)