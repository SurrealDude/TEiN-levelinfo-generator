
# Surreal's TEiN Levelinfo Generator

A modified version of Tyler's python script that generates levelinfo.txt files out of map.csv, tilemaps, and tilesets.txt.

## How to use
    1) Edit the code and add your TEiN and desired output filepaths.
    2) Run the script. (You'll need python. I'm so sorry.)

## Changes from Tyler's version:
- Levels get ordered correctly.
- Area names get added in (read from tilesets.txt) along with level number (only if world name doesn't end in 'x' 'xd' or 'xu', or if it doesn't have an area name)
- Level ids for regular levels that have tumors in them. (According to their order in levelinfo.)

## Known issues I'm never going to bother with
#### 1) Mega tumors and carts don't get added to level IDs
    
This is because secrets don't share area name with the main area, and even if I made it remove the 'x' 'xd' or 'xu' sufix, they don't always follow an order for them (1xd-2 before 1xu-1, for example.)

#### 2) Regular tumors in secret areas don't follow the right order

Same reason as the previous issue, if you added tumors in your secrets then the program wouldn't really have any way to check which tumor came first. It could, if it checked every level in order from map.csv and room connections, but I'm not going to do that idc.

#### 3) Level number shows unintended name

This is probably a bit too general, but if your tilemap is 1-1t for example, because you wanted to add a transition level to The End, it'll show up as "The End 1t" in your levelinfo. This is because I'm not a telepath, and neither is this stupid script, sadly. Just manually change the levels that are like that, it's honestly not that hard.

#### 4) Okay, the level number is fine, but the world name is different for this level because I added an exception in tilesets.txt

Okay, fair enough. I should've added that in somehow, it'd not be that hard I guess, but I don't care. Just do it manually, again. Or fork it and do it yourself, that's fine too.

#### 5) Regular levels are assigned "???" instead of using their area name

Tilesets.txt could be missing its area_name for that area. If not, does the world name end in 'x' 'xd' or 'xu'? If so, one of the unintended side-effects of trying to make it so secret areas get question marks is that you might want regular areas to use a suffix that ends in one of those. In that case, feel free to modify the code to fit your implementation for that area/s. Or do it manually.

#### 6) The code just straight up crashes

If you're running the code on a terminal with any kind of output, please check if it printed an error. Chances are there is something missing from your directory, like a tilesets.txt or something. Or there's an edge-case that I was too stupid to think of.

#### 7) There isn't an issue, I just think this code sucks

Damn. Well, you're probably right. 90% of it comes from the big man Tyler himself though, but I'll still take it for the other 10% I'm shamefully responsible for. It does what I want it to do, at least, so.