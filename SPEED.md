# What was done to make these games load faster

Produced by Jack Orville Rose Jr

Every page in this repo was loaded and timed. The slow ones were profiled, and the slowest start-up steps were rewritten. The numbered lists below say what was changed in each one. Levels, rules, sounds and pictures are meant to be the same as before.

**How it was timed.** The original page and the patched page were opened one after the other in Chrome with an empty profile, over a stand-in for GitHub Pages held to 100 Mbit a second and 30 ms, on a slow two-core computer with no graphics card. "Ready" is when the first screen is up and answers. Each figure is one visit, and two visits to the same page can differ by a tenth, so a small change either way means nothing. That computer cannot show what is gained from more processor cores or from a graphics driver that builds shaders side by side.

**Later visits.** What a game has downloaded is kept on the computer, so it starts without asking the site for each file again, and it also starts without a connection. A new publish clears it.

**If you build a game again** from its source folder, run `node speed/repatch.mjs ../JORJ1989F05/games/the-game` from the JORJ1989F10 repo afterwards. It puts the three.js patches back.

| Game | Ready before | Ready now | Changes |
|---|---:|---:|---:|
| Acceptable Losses | 2.8 s | 2.7 s | 14 |
| Chonk & Slim vs. the Baddies | 3.5 s | 3.3 s | 10 |
| Crumpet Squadron | 4.0 s | 3.3 s | 13 |
| Dead Mile | 5.4 s | 4.2 s | 16 |
| DoingTime | 0.7 s | 0.6 s | 11 |
| DoingTime Remastered | 3.5 s | 3.4 s | 9 |
| Gatepost 83 | 3.6 s | 3.1 s | 15 |
| Glimmer Tide | 0.2 s | 0.2 s | 3 |
| Guitar Practice Suite | 0.2 s | 0.3 s | 1 |
| Headcam Simulators | 0.5 s | 0.3 s | 11 |
| Inkbound | 3.9 s | 4.1 s | 6 |
| Inkbound Remastered | 6.5 s | 6.3 s | 7 |
| Last Ferry Signal | 2.8 s | 2.5 s | 11 |
| LockDown | 0.3 s | 0.3 s | 4 |
| LockDown Remastered | 21.2 s | 23.0 s | 4 |
| Musician Training Center | 0.2 s | 0.2 s | 3 |
| Night and Day | 3.8 s | 4.1 s | 8 |
| Night and Day Remastered | 8.1 s | 7.2 s | 11 |
| Polyglot | 3.5 s | 1.7 s | 6 |
| PopStudio03 | 0.9 s | 0.7 s | 11 |
| Resident Not Nice | 3.4 s | 3.4 s | 7 |
| Stuffing Showdown | 3.6 s | 1.2 s | 10 |
| Sunless Atlas | 3.7 s | 3.3 s | 13 |
| The Grumble of Jollywobble Hollow | 1.0 s | 1.0 s | 5 |
| The Hundred Nodes | 0.1 s | 0.1 s | 4 |
| The Last Warm Thing | 6.2 s | 5.7 s | 14 |
| Tis the Season | 0.4 s | 0.4 s | 6 |
| Wildroot | 2.8 s | 2.1 s | 11 |

## Acceptable Losses
`games/acceptable-losses/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 17 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
10. 4 typeface files are fetched with the page, so words do not appear late.
11. Its libraries were shipped with every comment and space. They are now squeezed, which saves 6 KB of download.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Chonk & Slim vs. the Baddies
`games/chonk-and-slim/`

1. The clay, fur and cloth detail picture looks its random numbers up in small tables instead of working out four sines for every sample (same picture).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 16 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 3 typeface files are fetched with the page, so words do not appear late.
8. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Crumpet Squadron
`games/crumpet-squadron/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 21 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 8 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 60 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 4 typeface files are fetched with the page, so words do not appear late.
10. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.

## Dead Mile
`games/dead-mile/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 3 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
10. 109 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
11. 4 typeface files are fetched with the page, so words do not appear late.
12. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
13. Its libraries were shipped with every comment and space. They are now squeezed, which saves 3 KB of download.
14. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
15. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
16. Pointing at Play in the library starts its downloads before you click.

## DoingTime
`games/doing-time/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 2 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## DoingTime Remastered
`games/doing-time-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 7 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
6. 10 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
8. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
9. Pointing at Play in the library starts its downloads before you click.

## Gatepost 83
`games/gatepost-83/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 11 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
10. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
11. 7 typeface files are fetched with the page, so words do not appear late.
12. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
13. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
14. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
15. Pointing at Play in the library starts its downloads before you click.

## Glimmer Tide
`games/glimmer-tide/`

1. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
2. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
3. Pointing at Play in the library starts its downloads before you click.

## Guitar Practice Suite
`games/guitar-practice/`

1. Pointing at Play in the library starts its downloads before you click.

## Headcam Simulators
`games/headcam-simulators/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 16 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
6. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
7. 34 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 1 typeface file is fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Inkbound
`games/inkbound/`

1. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
2. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
3. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
4. 2 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. Pointing at Play in the library starts its downloads before you click.

## Inkbound Remastered
`games/inkbound-4k/`

1. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
2. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
3. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
4. 14 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. 1 PNG picture is packed tighter with not one pixel changed, which saves 15 KB.
7. Pointing at Play in the library starts its downloads before you click.

## Last Ferry Signal
`games/last-ferry-signal/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 4 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
6. 48 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
7. 3 typeface files are fetched with the page, so words do not appear late.
8. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
9. 1 PNG picture is packed tighter with not one pixel changed, which saves 9 KB.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## LockDown
`games/lockdown/`

1. 1 code file is asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## LockDown Remastered
`games/lockdown-4k/`

1. 28 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## Musician Training Center
`games/training-center/`

1. 1 typeface file is fetched with the page, so words do not appear late.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Pointing at Play in the library starts its downloads before you click.

## Night and Day
`games/night-and-day/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
3. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
4. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
5. 3 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
6. 1 typeface file is fetched with the page, so words do not appear late.
7. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
8. Pointing at Play in the library starts its downloads before you click.

## Night and Day Remastered
`games/night-and-day-4k/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
7. 52 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 1 typeface file is fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Polyglot
`games/polyglot/`

1. The credit screen no longer holds a finished app back for 2.8 seconds: it stays up for 1.2.
2. 1 typeface file is fetched with the page, so words do not appear late.
3. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
4. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## PopStudio03
`games/popstudio-3/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. 21 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
6. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 2 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Resident Not Nice
`games/resident-not-nice/`

1. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
2. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
3. 11 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
4. Its libraries were shipped with every comment and space. They are now squeezed, which saves 448 KB of download.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
7. Pointing at Play in the library starts its downloads before you click.

## Stuffing Showdown
`games/stuffing-showdown/`

1. The 3D fur noise is worked out with plain numbers instead of making a dozen short lists for each of its 110,592 points (same noise).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 10 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 112 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Sunless Atlas
`games/sunless-atlas/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 4 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 69 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 5 typeface files are fetched with the page, so words do not appear late.
9. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. 1 PNG picture is packed tighter with not one pixel changed, which saves 39 KB.
12. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
13. Pointing at Play in the library starts its downloads before you click.

## The Grumble of Jollywobble Hollow
`games/jollywobble-hollow/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Laptops with two graphics chips are asked for the faster one.
4. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
5. Pointing at Play in the library starts its downloads before you click.

## The Hundred Nodes
`games/hundred-nodes/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## The Last Warm Thing
`games/last-warm-thing/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
4. Laptops with two graphics chips are asked for the faster one.
5. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
6. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
7. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
8. 13 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
10. 30 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
11. 2 typeface files are fetched with the page, so words do not appear late.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Tis the Season
`games/tis-the-season/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
3. Laptops with two graphics chips are asked for the faster one.
4. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## Wildroot
`games/wildroot/`

1. Creatures and props are sculpted only near their surface: empty air and solid inside are skipped four steps at a time (same shape).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
7. 120 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 4 typeface files are fetched with the page, so words do not appear late.
9. 2 PNG pictures are packed tighter with not one pixel changed, which saves 17 KB.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.
