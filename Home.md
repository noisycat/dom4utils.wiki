Welcome to the dom4utils wiki!
# Purpose

Lots of utilities used for playing or _digesting_ Dominions 4 games. 

# Roadmap

1. Province insertion / removal functionality
2. Province connection by province center distance
3. Layers for each type of path
4. Layers for white dots
5. Layers for province labels
6. Save into layer preserving image

# Using Illwinter's Dominions 4 Random Map Generator as a precursor to map_analyze.py

These are some application specific examples for use with someone who wants to lay down their own images. 

For more in-depth information, see documentation provided by Illwinter. [MapEdit Manual](http://www.illwinter.com/dom4/manual_mapedit.pdf)

## Provide provinces types, dots, and borders, but nothing else, in tester{.map,.rgb}:
### Windows:

### Linux:
    ~/.steam/steam/steamapps/common/Dominions4/dom4.sh -T --makemap tester --mapscol 0 0 0 255 --mapgcol 0 0 0 255 --mapdscol 0 0 0 255 --mapccol 0 0 0 255 --mapbcol 255 0 0 255 --mapsbcol 255 0 0 255 --mapnoise 0 --mapnospr

### Mac OS X:
    $ cd ~/Library/Application\ Support/Steam/SteamApps/common/Dominions4
    $ ./Dominions4.app/Contents/MacOS/Dominions4 -T --makemap tester --mapscol 0 0 0 255 --mapgcol 0 0 0 255 --mapdscol 0 0 0 255 --mapccol 0 0 0 255 --mapbcol 255 0 0 255 --mapsbcol 255 0 0 255 --mapnoise 0 --mapnospr