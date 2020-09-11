# Welcome to the beet-config wiki!

This is work in progress done in the hope that it might be useful.
Some shortcuts on what to do with beets

## Common Commands

### Move Album to Grouping Dir

    beet import -A /data/music/music_data/beets/1/101_Strings --set album_grouping=World

### Move a Singleton to Grouping Dir
    
    beet import -As  /data/music/music_data/beets/1/17_trouser_press_\(saturday_cl/11_-_17_trouser_press_.mp3 --set grouping=Rock

### Modify album fields

    beet modify -a genre:balkan genre='Balkan Pop'

In the context of album the artist field is albumartist.
The advantage of using modify vs import -A and --set is the Overview of changes which can be cancelled.
On the other hand a path does not work well in the album context.

### Delete File

    beet remove -df /data/music/music_data/beets/2/20_humanoid_boogie_\(radio_1_c/11_-_20_humanoid_boogie_.mp3

### Edit an Album

    beet edit -a -f albumartist_sort  -f genre -f album_grouping albumartist:A.R.E

### Find exact expression

    beet ls -a genre::^ambient$

this exludes genres like 'Dark Ambient' which would otherwise be in the resultset

## Using beets and mopidy

### Play Songs from the commandline

You can add the result of a beets query to mopidy tracklist like so:
 
    beet ls -f 'file://$path' artist:Brian Eno album:Before And After Science | mpc add

## Cleanup Filesystem with find

### Delete empty Dirs

     find .  -type d -empty -delete

### Delete hidden files

     find . -type f -name ".*" -delete

### Delete @eaDir

     find .  -type d -name "@eaDir" -exec rm -rf {} \;

### list Dirs and No. of files comtained

     find . -type 'f' -printf '%h\n' | sort | uniq -c | sort -g

### import as album when Dir has more than 3 files

     find . -type 'f' -printf '%h\n' | sort | uniq -c | sort -g | awk -F " " '$1>3{ print $NF }' | awk -F "/" '{print $1 "/" $2}' | xargs -n 1 beet import -A

### import as Singleton when Dir contains only 1 file

     find . -type 'f' -printf '%h\n' | sort | uniq -c | sort -g | awk -F " " '$1<2{ print $NF }' | awk -F "/" '{print $1 "/" $2}' | xargs -n 1 beet import -As