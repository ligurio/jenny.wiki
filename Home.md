Welcome to the jenny wiki!

#### Features:

- Sex: ♀️, ♂️
- Sport: 🏇, 🚴, 🚣, 🏊, ⛹️, ⛷
- Mood: 😃, 😉, 😋, 😎, 🤐, 🤒, 😠, 😦, 😧, 😨, 😴, 😌


#### Combinations:

```
$ ./jenny -n3 2 6 12
 1a 2d 3j 
 1b 2e 3i 
 1a 2a 3e 
 1a 2b 3a 
 1a 2c 3d 
 1b 2f 3l 
 1b 2b 3b 
 1a 2e 3c 
 1b 2c 3f 
 1a 2f 3g 
 1a 2c 3h 
 1a 2e 3k 
 1b 2a 3h 
 1b 2d 3k 
 1a 2a 3l 
 1a 2b 3l 
 1b 2d 3l 
 1a 2f 3k 
 1b 2a 3j 
 1b 2b 3j 
 1a 2c 3l 
 1a 2d 3i 
 1a 2e 3l 
 1b 2f 3i 
 1b 2a 3i 
 1a 2b 3i 
 1a 2c 3i 
 1b 2d 3h 
 1b 2e 3h 
 1b 2f 3h 
 1a 2a 3k 
 1a 2b 3h 
 1b 2c 3j 
 1b 2d 3g 
 1a 2e 3g 
 1a 2f 3j 
 1a 2a 3g 
 1b 2b 3g 
 1b 2c 3g 
 1a 2d 3f 
 1b 2e 3f 
 1a 2f 3f 
 1b 2a 3a 
 1a 2a 3b 
 1b 2b 3c 
 1b 2b 3d 
 1b 2c 3e 
 1a 2d 3e 
 1a 2e 3e 
 1a 2f 3e 
 1a 2c 3k 
 1b 2d 3d 
 1b 2e 3d 
 1a 2f 3d 
 1a 2f 3a 
 1a 2f 3b 
 1a 2f 3c 
 1a 2a 3f 
 1a 2b 3f 
 1b 2c 3c 
 1b 2d 3c 
 1a 2e 3j 
 1b 2d 3a 
 1a 2d 3b 
 1a 2a 3c 
 1a 2b 3e 
 1b 2c 3b 
 1b 2e 3b 
 1b 2c 3a 
 1a 2a 3d 
 1a 2b 3k 
 1b 2e 3a 
 1b 2a 3b 
 1b 2e 3l 
 1b 2e 3k 
 1b 2e 3j 
 1b 2e 3g 
 1b 2e 3e 
 1b 2f 3j 
 1b 2e 3c 
 1a 2a 3a 
 1b 2f 3c 
 1a 2d 3l 
 1b 2f 3a 
 1a 2d 3k 
 1b 2d 3j 
 1a 2d 3h 
 1b 2d 3i 
 1a 2d 3g 
 1b 2d 3f 
 1a 2f 3l 
 1b 2d 3e 
 1a 2d 3d 
 1b 2f 3k 
 1a 2d 3c 
 1b 2f 3f 
 1a 2e 3f 
 1b 2d 3b 
 1a 2d 3a 
 1b 2f 3e 
 1a 2f 3h 
 1b 2c 3l 
 1a 2c 3j 
 1b 2c 3k 
 1a 2c 3g 
 1b 2c 3i 
 1a 2c 3f 
 1b 2c 3h 
 1a 2c 3e 
 1b 2c 3d 
 1a 2c 3c 
 1b 2f 3g 
 1a 2c 3b 
 1b 2f 3d 
 1a 2c 3a 
 1b 2f 3b 
 1a 2e 3a 
 1b 2b 3l 
 1a 2b 3j 
 1b 2b 3k 
 1a 2b 3g 
 1b 2b 3i 
 1a 2e 3i 
 1b 2b 3h 
 1a 2e 3d 
 1b 2b 3f 
 1b 2a 3k 
 1a 2b 3d 
 1b 2a 3g 
 1a 2b 3c 
 1b 2a 3f 
 1a 2b 3b 
 1b 2a 3e 
 1a 2a 3j 
 1a 2a 3i 
 1b 2b 3e 
 1a 2a 3h 
 1b 2b 3a 
 1a 2e 3h 
 1b 2a 3l 
 1a 2e 3b 
 1b 2a 3d 
 1a 2f 3i 
 1b 2a 3c 
```

```
$ cat jenny.sed
# number the testcases
=


# Dimension 1
s/ 1a / ♀️ /g
s/ 1b / ♂️ /g

# Dimension 2
s/ 2a / horse_racing /g
s/ 2b / biking_man /g
s/ 2c / rowing_man /g
s/ 2d / swimming_man /g
s/ 2e / basketball_man /g
s/ 2f / skier /g

# Dimension 3
s/ 3a / smiley /g
s/ 3b / wink /g
s/ 3c / yum /g
```

```
$ sed -f jenny.sed output.txt
```