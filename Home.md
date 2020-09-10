#Welcome to the beet-config wiki!

This is work in progress done in the hope that it might be useful.
Some shortcuts on what to with beets

# Common Commands

### Move Album to Grouping Dir

    beet import -A /data/music/music_data/beets/1/101_Strings --set album_grouping=World

### Move a Singleton to Grouping Dir
    
    beet import -As  /data/music/music_data/beets/1/17_trouser_press_\(saturday_cl/11_-_17_trouser_press_.mp3 --set grouping=Rock

### Delete File

   beet remove -df /data/music/music_data/beets/2/20_humanoid_boogie_\(radio_1_c/11_-_20_humanoid_boogie_.mp3

### Edit an Album

   beet edit -a albumartist:A.R.E -f albumartist_sort  -f genre

### Find exact expression

   beet ls -a genre::^ambient$

this exludes genres like 'Dark Ambient' which would otherwise be in the resultset

# Using beets and mopidy

### Play Songs from the commandline

You can add the result of a beets query to mopidy tracklist like so:
 
    beet ls -f 'file://$path' artist:Brian Eno album:Before And After Science | mpc add