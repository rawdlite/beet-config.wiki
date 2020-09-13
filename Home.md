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

### Merge 2 or more albums
Different values for original_year, year, genre etc can cause beet to distribute files in separate albums.
These albums can have the same name yet have diferent ids.

1. Remove Files from existing albums

`beet remove album_id:5797`

2. Move Files to same Dir. Delete Duplicates

3. Write consistent Tags

`mid3v2 -A "Peel Session" -a "cLOUDDEAD" -y 2002 /path/* `

4. Import Album

`beet import -A /data/music/music_data/beets/-Indie/cLOUDDEAD/2002-Peel_Session --set album_grouping=Indie --set genre='Hip Hop' --set original_year=2002`
## Using beets and mopidy

### Play Songs from the commandline

You can add the result of a beets query to mopidy tracklist like so:
 
    beet ls -f 'file://$path' artist:Brian Eno album:Before And After Science | mpc add

### Play Contents of a Dir

    mpc clear
    find $1 -type f -exec mpc add file://{} \;
    mpc play

## Cleanup Filesystem with find

### Delete empty Dirs

     find .  -type d -empty -delete

### Delete hidden files

     find . -type f -name ".*" -delete

### Delete @eaDir

     find .  -type d -name "@eaDir" -exec rm -rf {} \;

### list Dirs and No. of files comtained

     find . -type 'f' -printf '%h\n' | sort | uniq -c | sort -g

### Script to import as album when Dir has more than 3 files (using parent dir)

     #!/bin/bash
     find "$PWD/$1" -type 'f' -printf '%h\n' | sort | uniq -c | sort -g | awk -F " " '$1>3{ print $NF "/.."}' | xargs -n 1 beet import -A

Need to use absolute path otherwise beets creates duplicate entries.
### import as Singleton when Dir contains only 1 file

     #!/bin/bash
     find "$PWD/$1" -type 'f' -printf '%h\n' | sort | uniq -c | sort -g | awk -F " " '$1<2{ print $NF }' | xargs -n 1 beet import -As