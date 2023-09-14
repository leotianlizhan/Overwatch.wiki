# Welcome to the OverStats wiki!
## Working with Images
### SVG
Use the instruction and amazing tool from this [StackOverflow post](https://stackoverflow.com/a/59094661) to process and save an SVG from the web:  

> When the SVG is integrated as <svg ...></svg> markup directly into the HTML page.
1. Right click on the SVG to inspect it in developer tools
2. Find the root of the <svg> element and right click to "Copy element"
3. Go to https://jakearchibald.github.io/svgomg/ and "Paste markup"
4. Download your optimized SVG file and enjoy

Then, use Android Studio's built-in tool to convert your downloaded SVG into an [vector drawable](https://developer.android.com/develop/ui/views/graphics/vector-drawable-resources) (a XML file).
### PNG and WEBP
Convert all PNG to WEBP using Android Studio's build-in tool. 

## Sourcing Assets
### Maps
Maps are sourced from StatBanana, a strategy planning tool. Coggle@ from StatBanana used to make incredibly polished high-resolution isometric maps, it was a ton of work, so definitely check them out. Here's where they host the map images:  
https://statbanana.com/images  
https://overwatch.statbanana.com/images (legacy)

### Hero Portraits
Two ways:  
1. Screenshot the scoreboard (Tab) in Practice Range.
2. Download images from official site for [Overwatch patch notes](https://overwatch.blizzard.com/en-us/news/patch-notes/).

### Hero Abilities
Official site and [wiki](https://overwatch.fandom.com/wiki/Overwatch_Wiki).

### Player Portraits
Potentially use "https://blzgdapipro-a.akamaihd.net/game/unlocks/0x025000000000114C.png", studying https://ow-api.com/docs/#complete-stats rn.
