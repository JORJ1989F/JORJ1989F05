# What was done to make these games load faster

Produced by Jack Orville Rose Jr

Every page in this repo was loaded and timed. The slow ones were profiled, and the slowest start-up steps were rewritten. The numbered lists below say what was changed in each one. Levels, rules, sounds and pictures are meant to be the same as before.

**On a Windows PC with Intel graphics.** The first visit is mostly spent building shaders, and the table below does not show that, because it was timed without a graphics card. Measured on a Windows PC with Intel UHD 630 graphics: twenty ordinary shaders took about 10 seconds one after another and 4.7 seconds started together. The texture painters that were split up went from 9 to 2.4 seconds (Kitefur), from 7.8 to 1.2 seconds (Duskbell, Quiltwake, Tidelost) and from over 60 seconds to about 1 second for ten materials (Seamrippers). These are shader timings, not whole page loads. After the first visit Chrome keeps the finished shaders.

**How it was timed.** The original page and the patched page were opened one after the other in Chrome with an empty profile, over a stand-in for GitHub Pages held to 100 Mbit a second and 30 ms, on a slow two-core computer with no graphics card. "Ready" is when the first screen is up and answers. Each figure is one visit, and two visits to the same page can differ by a tenth, so a small change either way means nothing. That computer cannot show what is gained from more processor cores or from a graphics driver that builds shaders side by side.

**Later visits.** What a game has downloaded is kept on the computer, so it starts without asking the site for each file again, and it also starts without a connection. A new publish clears it.

**If you build a game again** from its source folder, run `node speed/repatch.mjs ../JORJ1989F05/games/the-game` from the JORJ1989F10 repo afterwards. It puts the three.js patches back.

| Game | Ready before | Ready now | Changes |
|---|---:|---:|---:|
| Acceptable Losses | 2.8 s | 2.7 s | 17 |
| Chonk & Slim vs. the Baddies | 3.5 s | 3.3 s | 12 |
| Crumpet Squadron | 4.0 s | 3.3 s | 14 |
| Dead Mile | 5.4 s | 4.2 s | 17 |
| DoingTime | 0.7 s | 0.6 s | 12 |
| DoingTime Remastered | 3.5 s | 3.4 s | 10 |
| Gatepost 83 | 3.6 s | 3.1 s | 18 |
| Glimmer Tide | 0.2 s | 0.2 s | 3 |
| Guitar Practice Suite | 0.2 s | 0.3 s | 1 |
| Headcam Simulators | 0.5 s | 0.3 s | 12 |
| Inkbound | 3.9 s | 4.1 s | 6 |
| Inkbound Remastered | 6.5 s | 6.3 s | 7 |
| Last Ferry Signal | 2.8 s | 2.5 s | 12 |
| LockDown | 0.3 s | 0.3 s | 4 |
| LockDown Remastered | 21.2 s | 23.0 s | 4 |
| Musician Training Center | 0.2 s | 0.2 s | 3 |
| Night and Day | 3.8 s | 4.1 s | 8 |
| Night and Day Remastered | 8.1 s | 7.2 s | 12 |
| Polyglot | 3.5 s | 1.7 s | 6 |
| PopStudio03 | 0.9 s | 0.7 s | 12 |
| Resident Not Nice | 3.4 s | 3.4 s | 7 |
| Stuffing Showdown | 3.6 s | 1.2 s | 11 |
| Sunless Atlas | 3.7 s | 3.3 s | 14 |
| The Grumble of Jollywobble Hollow | 1.0 s | 1.0 s | 6 |
| The Hundred Nodes | 0.1 s | 0.1 s | 4 |
| The Last Warm Thing | 6.2 s | 5.7 s | 15 |
| Tis the Season | 0.4 s | 0.4 s | 7 |
| Wildroot | 2.8 s | 2.1 s | 12 |

## Acceptable Losses
`games/acceptable-losses/`

1. The shader that paints the textures was one giant program for all materials; it is now one small program per material, all built side by side (same picture).
2. Bumps are painted in one short loop instead of three to five written-out copies of the whole material, so Windows builds the shader several times faster (same picture).
3. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
4. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
5. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
6. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
7. Laptops with two graphics chips are asked for the faster one.
8. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
9. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
10. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
11. 17 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
12. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
13. 4 typeface files are fetched with the page, so words do not appear late.
14. Its libraries were shipped with every comment and space. They are now squeezed, which saves 6 KB of download.
15. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
16. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
17. Pointing at Play in the library starts its downloads before you click.

## Chonk & Slim vs. the Baddies
`games/chonk-and-slim/`

1. The clay, fur and cloth detail picture looks its random numbers up in small tables instead of working out four sines for every sample (same picture).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shaders are built once, for the picture the game draws into. They used to be built a second time for a screen format that was never used.
5. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
6. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
7. Laptops with two graphics chips are asked for the faster one.
8. 16 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
9. 3 typeface files are fetched with the page, so words do not appear late.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

## Crumpet Squadron
`games/crumpet-squadron/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 21 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
8. 8 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
9. 60 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. 4 typeface files are fetched with the page, so words do not appear late.
11. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
12. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## Dead Mile
`games/dead-mile/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
7. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
8. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
9. 3 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
10. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
11. 109 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
12. 4 typeface files are fetched with the page, so words do not appear late.
13. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
14. Its libraries were shipped with every comment and space. They are now squeezed, which saves 3 KB of download.
15. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
16. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
17. Pointing at Play in the library starts its downloads before you click.

## DoingTime
`games/doing-time/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
7. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
8. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
9. 2 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

## DoingTime Remastered
`games/doing-time-4k/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 7 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 10 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
9. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
10. Pointing at Play in the library starts its downloads before you click.

## Gatepost 83
`games/gatepost-83/`

1. The texture-painting shaders are all built side by side instead of one after another.
2. Bumps are painted in one short loop instead of three to five written-out copies of the whole material, so Windows builds the shader several times faster (same picture).
3. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
4. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
5. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
6. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
7. Laptops with two graphics chips are asked for the faster one.
8. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
9. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
10. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
11. 11 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
12. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
13. 1 picture, model and data file start downloading at once, behind the code, instead of waiting for the game to ask.
14. 7 typeface files are fetched with the page, so words do not appear late.
15. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
16. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
17. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
18. Pointing at Play in the library starts its downloads before you click.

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
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 16 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
8. 34 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 1 typeface file is fetched with the page, so words do not appear late.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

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
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 4 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
7. 48 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
8. 3 typeface files are fetched with the page, so words do not appear late.
9. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
10. 1 PNG picture is packed tighter with not one pixel changed, which saves 9 KB.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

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
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
8. 52 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 1 typeface file is fetched with the page, so words do not appear late.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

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
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. 21 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
7. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 2 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 3 typeface files are fetched with the page, so words do not appear late.
10. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.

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
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 10 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
8. 2 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
9. 112 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
10. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
11. Pointing at Play in the library starts its downloads before you click.

## Sunless Atlas
`games/sunless-atlas/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 4 files the game waits for before anything else are marked as urgent, so they go ahead of the rest of the downloads.
8. 69 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 5 typeface files are fetched with the page, so words do not appear late.
10. The loading cover clears in 0.15 seconds once the game is ready, instead of a slow fade.
11. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
12. 1 PNG picture is packed tighter with not one pixel changed, which saves 39 KB.
13. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
14. Pointing at Play in the library starts its downloads before you click.

## The Grumble of Jollywobble Hollow
`games/jollywobble-hollow/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Laptops with two graphics chips are asked for the faster one.
5. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
6. Pointing at Play in the library starts its downloads before you click.

## The Hundred Nodes
`games/hundred-nodes/`

1. Words show at once in a stand-in typeface and change over when the game’s own arrives, instead of staying invisible.
2. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
3. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
4. Pointing at Play in the library starts its downloads before you click.

## The Last Warm Thing
`games/last-warm-thing/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
5. Laptops with two graphics chips are asked for the faster one.
6. The lighting script starts building its five picture shaders as soon as the canvas exists, not on the first frame.
7. The lighting script’s safety check on the first six surfaces is remembered, so only the first visit waits for it.
8. The lighting script no longer reads the view size back from the graphics card. That made every single frame wait.
9. 13 code files are asked for at the top of the page, all together. Before, each was found only after the one before it had arrived.
10. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
11. 30 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
12. 2 typeface files are fetched with the page, so words do not appear late.
13. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
14. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
15. Pointing at Play in the library starts its downloads before you click.

## Tis the Season
`games/tis-the-season/`

1. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
2. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
3. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
4. Laptops with two graphics chips are asked for the faster one.
5. What it downloads is kept on the computer, so later visits do not ask the site for each file again. A new publish clears it.
6. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
7. Pointing at Play in the library starts its downloads before you click.

## Wildroot
`games/wildroot/`

1. Creatures and props are sculpted only near their surface: empty air and solid inside are skipped four steps at a time (same shape).
2. Every shader the first view needs is started at once, so the graphics driver builds them side by side instead of one after another.
3. Whenever something new comes into view, all the shaders it needs are started together. Before, the game started one, waited for it, drew, and only then started the next.
4. Shader logs are no longer read back after every build. Each read made the page stop and wait for the graphics card.
5. Large pictures for the 3D surfaces are unpacked on other processor cores, so loading them no longer freezes the page.
6. Laptops with two graphics chips are asked for the faster one.
7. 1 file the game waits for before anything else is marked as urgent, so it goes ahead of the rest of the downloads.
8. 120 pictures, models and data files start downloading at once, behind the code, instead of waiting for the game to ask.
9. 4 typeface files are fetched with the page, so words do not appear late.
10. 2 PNG pictures are packed tighter with not one pixel changed, which saves 17 KB.
11. Distances are worked out with a routine about five times faster than the browser’s own Math.hypot, from the first line of the page.
12. Pointing at Play in the library starts its downloads before you click.
