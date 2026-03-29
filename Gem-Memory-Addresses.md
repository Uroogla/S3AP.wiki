Below is the bitmask for a save file that has collected every gem. Notes are made for some other permanent flags that are set in this data array (for example, multigem chests receive a bit when broken, such that they do not respawn). Each row indicates the number of gems in it, to help with verification.

Be careful about endianness. PSX uses little endian, meaning that the if the word at 0x67300 is 0x12345678, then the byte at 0x67300 is 0x78, not 0x12.

Spyro 3 has two North American releases, with different memory addresses.  All of these addresses were collected on the 1.1 (greatest hits) release.  For each of these values, the 1.0 address can be obtained by subtracting 0xE0 from the 1.1 address.  Note that this does not apply to all memory addresses, just those below.

Some emulators will expect the use of memory addresses beginning with 0x8 rather than 0x0. Duckstation generally works best writing to 0x0, but under normal circumstances, the values should be synced.


## Sunrise Spring

gem mask
```
0x00071b90   0xfbffffff   31
0x00071b94   0xc7ffffff   29
0x00071b98   0xefffffff   31
0x00071b9c   0xf9ffffff   30
0x00071ba0   0x003fbfff   21   => 142 (47, 59, 25, 11)
```

Life bottle by pond
`0x00071ba0   0x00004000`

Life bottle by Sheila
`0x00071b90   0x04000000`

First Zoe
`0x00071b98   0x10000000`

Superfly Zoe
`0x00071b9c   0x04000000`

Camera Zoe
`0x00071b94   0x10000000`

Zoe to Crawdad
`0x00071b94   0x08000000`

Individual gem notes:

- Sunrise green gem left of starting pond (2) - 00071b90 -> 0x01
- Sunrise blue gem left and front of start (5) - 00071b90 -> 0x02
- Sunrise red gem left of starting pond (1) - 00071b90 -> 0x04
- Sunrise leftmost green gem on first step in front of start (2) - 00071b90 -> 0x08
- Sunrise basket behind Isabelle (2) - 00071b90 -> 0x10
- Sunrise first basket right and back of start (2) - 00071b90 -> 0x20
- Sunrise green gem left of start (2) - 00071b90 -> 0x40
- Sunrise blue gem right of start (5) - 00071b90 -> 0x80

- Sunrise red gem left of start (1) - 00071b91 -> 0x01
- Sunrise basket in front of Isabelle (2) - 00071b91 -> 0x02
- Sunrise leftmost red gem on first step in front of start (1) - 00071b91 -> 0x04
- Sunrise green gem behind Sunny Villa (2) - 00071b91 -> 0x08
- Sunrise basket on ledge by Cloud Spires (5) 00071b91 -> 0x10
- Sunrise red gem on ledge by Cloud Spires (1) - 00071b91 -> 0x20
- Sunrise green gem on ledge by Cloud Spires (2) - 00071b91 -> 0x40
- Sunrise second vase under steps by Hunter (5) - 00071b91 -> 0x80

- Sunrise red gem right of Sunny Villa (1) - 00071b92 -> 0x01
- Sunrise rightmost red gem on first step in front of start (1) - 00071b92 -> 0x02
- Sunrise red gem by Isabelle (1) - 00071b92 -> 0x04
- Sunrise second basket on right side second step in front of start (1) - 00071b92 -> 0x08
- Sunrise first basket on right side second step in front of start (2) - 00071b92 -> 0x10
- Sunrise basket left of Zoe by start (2) - 00071b92 -> 0x20
- Sunrise second basket right and back of start (2) - 00071b92 -> 0x40
- Sunrise first vase by Zoe near Molten Crater (10) - 00071b92 -> 0x80

- Sunrise red gem on right side of grass by balloon (1) - 00071b93 -> 0x01
- Sunrise red gem behind Sunny Villa to the right (1) - 00071b93 -> 0x02
- Sunrise second vase by Zoe near Molten Crater (10) - 00071b93 -> 0x08
- Sunrise red gem across from cave entrance (1) - 00071b93 -> 0x10
- Sunrise second vase behind Molten Crater (5) - 00071b93 -> 0x20
- Sunrise first vase behind Molten Crater (2) - 00071b93 -> 0x40
- Sunrise second basket behind Molten Crater (2) - 00071b93 -> 0x80

- Sunrise basket right of Mushroom Speedway (5) - 00071b94 -> 0x01
- Sunrise blue gem on right side of first step of path to Molten Crater (5) - 00071b94 -> 0x02
- Sunrise first basket on fifth step to Mushroom Speedway (10) - 00071b94 -> 0x04
- Sunrise third red gem behind Molten Crater (1) - 00071b94 -> 0x08
- Sunrise red gem by Hunter near Seashell Shores (1) - 00071b94 -> 0x10
- Sunrise red gem left and back of start (1) - 00071b94 -> 0x20
- Sunrise green gem left and back of start (2) - 00071b94 -> 0x40
- Sunrise green gem by tree in front of Sheila's Alp (2) - 00071b94 -> 0x80

- Sunrise blue gem right of cave entrance (5) - 00071b95 -> 0x01
- Sunrise blue gem on second step of path to Molten Crater (5) - 00071b95 -> 0x02
- Sunrise second green gem on cave right side (2) - 00071b95 -> 0x04
- Sunrise red gem at end of cave (1) - 00071b95 -> 0x08
- Sunrise red gem on cave right side (1) - 00071b95 -> 0x10
- Sunrise first vase under steps by Hunter (5) - 00071b95 -> 0x20
- Sunrise second basket around balloon (2) - 00071b95 -> 0x40
- Sunrise second basket in front of start (2) - 00071b95 -> 0x80

- Sunrise first basket in front of start (2) - 00071b96 -> 0x01
- Sunrise basket left of starting pond (2) - 00071b96 -> 0x02
- Sunrise first basket around balloon (2) - 00071b96 -> 0x04
- Sunrise second vase around balloon (2) - 00071b96 -> 0x08
- Sunrise third vase around balloon (2) - 00071b96 -> 0x10
- Sunrise green gem around balloon (2) - 00071b96 -> 0x20
- Sunrise second red gem around balloon (1) - 00071b96 -> 0x40
- Sunrise first red gem around balloon (1) - 00071b96 -> 0x80

- Sunrise first basket past starting pond (2) - 00071b97 -> 0x01
- Sunrise red gem under Cloud Spires (1) - 00071b97 -> 0x02
- Sunrise red gem on first step right of stream by start (1) - 00071b97 -> 0x04
- Sunrise red gem by tree in front of Sheila's Alp (1) - 00071b97 -> 0x40
- Sunrise second basket past starting pond (2) - 00071b97 -> 0x80

- Sunrise red gem past starting pond (1) - 00071b98 -> 0x01
- Sunrise green gem past starting pond (2) - 00071b98 -> 0x02
- Sunrise first red gem right of Sunny Villa (1) - 00071b98 -> 0x04
- Sunrise second red gem right of Sunny Villa (1) - 00071b98 -> 0x08
- Sunrise first vase around balloon (2) - 00071b98 -> 0x10
- Sunrise gold gem on third step to Hunter (10) - 00071b98 -> 0x20
- Sunrise gold gem on cave right side (10) - 00071b98 -> 0x40
- Sunrise second basket on left side of first step of path to Molten Crater (2) - 00071b98 -> 0x80

- Sunrise first basket on left side of first step of path to Molten Crater (2) - 00071b99 -> 0x01
- Sunrise red gem on right side of path to Molten Crater (1) - 00071b99 -> 0x02
- Sunrise red gem on first step to Hunter (1) - 00071b99 -> 0x04
- Sunrise red gem under ledge by Cloud Spires (1) - 00071b99 -> 0x08
- Sunrise green gem under ledge by Cloud Spires (2) - 00071b99 -> 0x10
- Sunrise green gem under Cloud Spires (2) - 00071b99 -> 0x20
- Sunrise green gem on second step to Hunter (2) - 00071b99 -> 0x40
- Sunrise basket on steps by Hunter (5) - 00071b99 -> 0x80

- Sunrise red gem by Zoe near Molten Crater (1) - 00071b9a -> 0x01
- Sunrise green gem on first step to Mushroom Speedway (2) - 00071b9a -> 0x02
- Sunrise green gem on fourth step to Mushroom Speedway (2) - 00071b9a -> 0x04
- Sunrise green gem on right side of grass by balloon (2) - 00071b9a -> 0x08
- Sunrise red gem in front of balloon (1) - 00071b9a -> 0x10
- Sunrise green gem in front of balloon (2) - 00071b9a -> 0x20
- Sunrise green gem in front of Mushroom Speedway (2) - 00071b9a -> 0x40
- Sunrise blue gem right of Molten Crater (5) - 00071b9a -> 0x80

- Sunrise green gem right of Molten Crater (2) - 00071b9b -> 0x01
- Sunrise first red gem behind Molten Crater (1) - 00071b9b -> 0x02
- Sunrise second red gem behind Molten Crater (1) - 00071b9b -> 0x04
- Sunrise blue gem left of Molten Crater (5) - 00071b9b -> 0x08
- Sunrise first underwater vase by path to Mushroom Speedway (10) - 00071b9b -> 0x20
- Sunrise first underwater vase by balloon (10) - 00071b9b -> 0x40
- Sunrise second underwater vase by balloon (2) - 00071b9b -> 0x80

- Sunrise underwater vase behind Seashell Shores (1) - 00071b9c -> 0x01
- Sunrise first basket behind Molten Crater (2) - 00071b9c -> 0x02
- Sunrise red gem on left side of path to Molten Crater (1) - 00071b9c -> 0x04
- Sunrise red gem on second step of path to Molten Crater (1) - 00071b9c -> 0x08
- Sunrise basket left of Molten Crater (10) - 00071b9c -> 0x10
- Sunrise second green gem behind Molten Crater (2) - 00071b9c -> 0x20
- Sunrise green gem left of Molten Crater (2) - 00071b9c -> 0x40
- Sunrise underwater red gem behind Seashell Shores (1) - 00071b9c -> 0x40

- Sunrise second underwater green gem by Hunter (2) - 00071b9d -> 0x01
- Sunrise underwater blue gem by path to Mushroom Speedway (5) - 00071b9d -> 0x02
- Sunrise underwater blue gem by Bruce (5) - 00071b9d -> 0x04
- Sunrise second basket on first step to Mushroom Speedway (10) - 00071b9d -> 0x08
- Sunrise first basket on first step to Mushroom Speedway (5) - 00071b9d -> 0x10
- Sunrise first underwater green gem by Hunter (2) - 00071b9d -> 0x20
- Sunrise underwater red gem by path to Mushroom Speedway (1) - 00071b9d -> 0x40
- Sunrise underwater red gem by balloon (1) - 00071b9d -> 0x80

- Sunrise underwater red gem by Bruce (1) - 00071b9e -> 0x01
- Sunrise underwater green gem near balloon (2) - 00071b9e -> 0x02
- Sunrise underwater green gem behind Seashell Shores (2) - 00071b9e -> 0x04
- Sunrise first basket under cave entrance (1) - 00071b9e -> 0x08
- Sunrise first basket by tree in front of Sheila's Alp (2) - 00071b9e -> 0x10
- Sunrise second basket by tree in front of Sheila's Alp (2) - 00071b9e -> 0x20
- Sunrise green gem next to Cloud Spires (2) - 00071b9e -> 0x40
- Sunrise second basket on cave right side (2) - 00071b9e -> 0x80

- Sunrise first green gem behind Molten Crater (2) - 00071b9f -> 0x01
- Sunrise leftmost red gem on second step in front of start (1) - 00071b9f -> 0x08
- Sunrise second basket behind Sunny Villa (10) - 00071b9f -> 0x10
- Sunrise first basket behind Sunny Villa (5) - 00071b9f -> 0x20
- Sunrise second red gem on cave left side (1) - 00071b9f -> 0x40
- Sunrise first basket on cave right side (2) - 00071b9f -> 0x80

- Sunrise basket at end of cave (5) - 00071ba0 -> 0x01
- Sunrise red gem left of Sheila's Alp (1) - 00071ba0 -> 0x02
- Sunrise green gem left of Sheila's Alp (2) - 00071ba0 -> 0x04
- Sunrise second basket under cave entrance (1) - 00071ba0 -> 0x08
- Sunrise first green gem at end of cave (2) - 00071ba0 -> 0x10
- Sunrise first red gem on cave left side (1) - 00071ba0 -> 0x20
- Sunrise basket on cave left side (5) - 00071ba0 -> 0x40
- Sunrise first green gem on cave right side (2) - 00071ba0 -> 0x80

- Sunrise green gem on cave left side (2) - 00071ba1 -> 0x01
- Sunrise second green gem at end of cave (2) - 00071ba1 -> 0x02
- Sunrise second underwater vase by path to Mushroom Speedway (2) - 00071ba1 -> 0x04
- Sunrise second basket on left side of grass by balloon (5) - 00071ba1 -> 0x08
- Sunrise first basket on left side of grass by balloon (5) - 00071ba1 -> 0x10
- Sunrise red gem on left side of grass by balloon (1) - 00071ba1 -> 0x20
- Sunrise second basket in cave entrance (10) - 00071ba1 -> 0x80

- Sunrise first basket in cave entrance (5) - 00071ba2 -> 0x01
- Sunrise second basket on fifth step to Mushroom Speedway (5) - 00071ba2 -> 0x02
- Sunrise red gem by tree across from Mushroom Speedway (1) - 00071ba2 -> 0x04
- Sunrise first vase left of Mushroom Speedway (5) - 00071ba2 -> 0x08
- Sunrise red gem on second step to Mushroom Speedway (1) - 00071ba2 -> 0x10
- Sunrise second vase left of Mushroom Speedway (5) - 00071ba2 -> 0x20


UNUSED ADDRESSES/INDICES (0-based): 0 to 141 inclusive
```
00071b93 -> 0x04 (26)
00071b97 -> 0x08 (59)
00071b97 -> 0x10 (60)
00071b97 -> 0x20 (61)
00071b9b -> 0x10 (92)
00071b9f -> 0x02 (121)
00071b9f -> 0x04 (122)
00071ba1 -> 0x40 (134)
```


## Sunny Villa

Gems Outside Sheila
```
0x00071bb0   0xffffefff   31
0x00071bb4   0xfdfffffc   29
0x00071bb8   0xffffffff   32
0x00071bbc   0x000000ff    8
0x00071bc0   0x00000000
0x00071bc4   0xffff87fe   27
0x00071bc8   0x074fcbe0   16
```

Gems In Sheila
```
0x00071bb0   0x00000000
0x00071bb4   0x00000000
0x00071bb8   0x00000000
0x00071bbc   0xffffef00   23
0x00071bc0   0xfdffffff   31
0x00071bc4   0x00000001    1    -> 198 (105, 65, 23, 5)
0x00071bc8   0x00000000
```

Big Enemy Zoe
`0x00071bb0   0x00001000`

Save Zoe
`0x00071bb4   0x02000000`

Headbash Chest 1
`0x00071bc0   0x02000000`

Headbash Chest 2
`0x00071bbc   0x00001000`

Life Bottle 1
`0x00071bb4   0x00000001`

Life Bottle 2 by Skate
`0x00071bb4   0x00000002`


## Cloud Spires
Gems before Moneybags
```
0x00071bd0   0xfffe00f8   20
0x00071bd4   0xc3c06007   11
0x00071bd8   0xf7e821ff   21
0x00071bdc   0x00007be9   11
```

Gems after Moneybags
```
0x00071bd0   0x0001ff05   11
0x00071bd4   0x3c3f9ff8   21
0x00071bd8   0x0016de00    9    (0x00001000 falls to level start in easy mode)
0x00071bdc   0xffff8416   21
0x00071be0   0x00feffff   23   -> 148 (this does not match the total on the community spreadsheet!)
```

Metal Zoe
`0x00071bd8   0x08000000`

Hover Zoe
`0x00071bd8   0x00010000`

Life Bottle
`0x00071bd0   0x00000002`


## Molten Crater

Main Area
```
0x00071bf0   0xefffffcf   29
0x00071bf4   0x3fffffff   30
0x00071bf8   0x00007fbf   14
```

Byrd
```
0x00071bf0   0x00000000
0x00071bf4   0x00000000
0x00071bf8   0xffff8000   17
0x0007abfc   0x00007eff   14
```

Moneybags
```
0x00071bf0   0x00000000
0x00071bf4   0x00000000
0x00071bf8   0x00000000
0x0007abfc   0xf7ff8000   16
0x0007ac00   0x1ffefffb   27   -> 147
```

Life Bottle
`0x00071c00   0x00000004`

Key Chest
`0x00071bf0   0x10000000`

Strong Chest
`0x00071bfc   0x08000000`

Byrd Basket
`0x00071bfc   0x00000100`

Zoe
`0x00071bf8   0x00000040`


## Seashell Shore

Outside
```
0x00071c10   0xffffffff   32
0x00071c14   0xf7fffffe   30
0x00071c18   0xffffffff   32
0x00071c1c   0xfcf7ffc2   24
0x00071c20   0x0000001f    5
0x00071c24   0x00000000
0x00071c28   0xfffc0000   14
0x00071c2c   0x0000007b    6
```

Sheila
```
0x00071c10   
0x00071c14   
0x00071c18   
0x00071c1c   
0x00071c20   0xbf080580   11
0x00071c24   0x2e858107   12
0x00071c28   0x00008014    3   -> 169
0x00071c2c  
``` 

Zoe 1
`0x00071c1c   0x00000004`

Zoe 2
`0x00071c14   0x08000000`

Headbash Chest
`0x00071c24   0x00000200`

Life Bottle
`0x00071c14   0x00000001`


## Mushroom Speedway

Gem Mask
```
0x00071c30   0xffbc0fff
0x00071c34   0x0000007f
```

## Sheila's Alp

Gem Mask
```
0x00071c50   0xdfaf9fff   27
0x00071c54   0xfbfdffff   30
0x00071c58   0xffffffff   32
0x00071c5c   0xfafe0fc3   21
0x00071c60   0x000000ef    7   117 (46, 32, 23, 15, 1)
```

Headbash Chest 1
`0x00071c50   0x20000000`
Headbash Chest 2
`0x00071c5c   0x01000000`
Headbash Chest 3
`0x00071c50   0x00002000`
Headbash Chest 4
`0x00071c50   0x00004000`
Hut 1
`0x00071c5c   0x00000020`
Hut 2
`0x00071c5c   0x00000004`
Hut 3
`0x00071c5c   0x00000008`
Hut 4
`0x00071c5c   0x00000010`
Headbash Chest 5
`0x00071c50   0x00400000`
Headbash Chest 6
`0x00071c50   0x00100000`
Life Bottle
`0x00071c54   0x04000000`
Zoe
`0x00071c54   0x00020000`


## Crawdad Farm

Gem Mask
```
0x00071c90   0x24700400   6
0x00071c94   0x1707fe30  16
0x00071c98   0xd0000f80   8
0x00071c9c   0x001f0038   8
0x00071ca0   0x205f8400   9  -> 47
```


## Midday Gardens

Gem Mask
```
0x00071cb0   0xffffffff   32
0x00071cb4   0xffffffff   32
0x00071cb8   0xfcffff7f   29
0x00071cbc   0xdfffefff   30  -> 123
```

Zoe
`0x00071cb8   0x01000000`

Zoe Spider Town
`0x00071cb8   0x00000080`

Headbash Chest 1
This chest by the balloon seems to behave different from the others

Headbash Chest 2
`0x00071cbc   0x00001000`

Strong chest
`0x00071cbc   0x20000000`


## Icy Peak

Gem Mask
```
0x00071cd0   0xfefbefff   29
0x00071cd4   0xfffdffff   31
0x00071cd8   0xfbfffe7f   29
0x00071cdc   0xfdffffff   31
0c00071ce0   0xffffffff   32
0c00071ce4   0x01ffbbff   23   -> 175
```

Headbash Chest 1
`0x00071cd8   0x00000100`

Headbash Chest 2
`0x00071cd4   0x00020000`

Strong Chest 1
`0x00071cd0   0x01000000`

Strong Chest 2
`0x00071cd8   0x04000000`

Strong Chest 3
`0x00071ce4   0x00000400`

Life Bottle
`0x00071cd8   0x00000080`


## Enchanted Towers

Gems (437)
```
0x00071cf0   0xffffffff   32
0x00071cf4   0xfe03887f   18
0x00071cf8   0xe037eaff   21
0x00071cfc   0xff8607ff   22
0x00071d00   0xfffbffff   31
0x00071d04   0xfffff7ff   31
```

Byrd Gems
```
0x00071cf0   0x00000000
0x00071cf4   0x00007780    7
0x00071cf8   0x00001500    3
0x00071cfc   0x0079f000    9   -> 174 - this does not match the community spreadsheet
0x00071d00   
0x00071d04
```

Life Bottle
`0x00071cf4   0x00200000`

Headbash Chest 1+2
Like the one in Midday Gardens Home, these do not seem to behave like the others and have no memory spot.


## Spooky Swamp

Before Moneybags (219)
```
0x00071d10   0xf8c1ffef   23
0x00071d14   0xc0486fcf   16
0x00071d18   0xfe0f77ff   25
0x00071d1c   0x0000007f    7
```

After Moneybags
```
0x00071d10   0x073c0000    7
0x00071d14   0x3b979030   14
0x00071d18   0x01f00000    5
0x00071d1c   0xfdffdf00   22
0x00071d20   0xffffffff   32   -> 151
```

Key Chest
`0x00071d14   0x04000000`

Headbash Chest 1
`0x00071d10   0x00000010`

Headbash Chest 2
`0x00071d10   0x00020000`

Headbash Chest 3
`0x00071d14   0x00200000`

Headbash Chest 4
`0x00071d1c   0x00000080`

Headbash Chest 5
`0x00071d1c   0x00002000`

Headbash Chest 6
`0x00071d1c   0x02000000`


## Bamboo Terrace

Before Bentley
```
0x00071d30   0xffffffff   32
0x00071d34   0xff0fffff   28
0x00071d38   0x3fffefff   29
0x00071d3c   0x0003ffff   18
```

After Bentley
```
0x00071d30   
0x00071d34   
0x00071d38   
0x00071d3c   0xcff80000   11
0x00071d40   0x3fffdfff   29
0x00071d44   0x5081333a   12   -> 159
```

Life Bottle 1
`0x00071d34   0x00100000`

Life Bottle 2
`0x00071d34   0x00200000`

Life Bottle 3
`0x00071d34   0x00800000`

Life Bottle 4
`0x00071d34   0x00400000`

Life Bottle 5 Bentley
`0x00071d40   0x00002000`

? Bottle
`0x00071d38   0x00001000`

Strong chest 1
`0x00071d3c   0x20000000`

Strong chest 2
`0x00071d3c   0x10000000`

Strong chest 3
`0x00071d44   0x01000000`


## Country Speedway

Gems
```
0x00071d50   0xffffffff
```


## Sgt. Byrd's Base

Gems
```
0x00071d70   0xffffeddf   29
0x00071d74   0x307bffff   24
0x00071d78   0xfffffffe   31
0x00071d7c   0xffdfff1f   28
0x00071d80   0x0000001f    5  -> 117
```

Strong Chest 1
`0x00071d7c   0x00200000`

Strong Chest 2
`0x00071d70   0x00001000`

Strong Chest 3
`0x00071d70   0x00000200`

Life Bottle
`0x00071d74   0x00040000`


## Spider Town

Gems
```
0x00071db0   0xfffffeff   31
0x00071db4   0x0001de00    7
0x00071db8   0x04000004    2
0x00071dbc   0x000fe000    7  -> 47
```


## Evening Lake

Gems
```
0x00071dd0   0xbfffffff   31
0x00071dd4   0xe7ffffef   29
0x00071dd8   0x0000fffd   15   -> 75
```

Life Bottle
`0x00071dd0   0x40000000`

Zoe
`0x00071dd8   0x00000002`

Headbash Chest
`0x00071dd4   0x00000010`


## Frozen Altars

Gems
```
0x00071df0   0xffffffff   32
0x00071df4   0xffc7ffff   29
0x00071df8   0xdf5dfdff   27
0x00071dfc   0xffe737ff   27
0x00071e00   0x00003fff   14   -> 129
```

Headbash Chest
`0x00071df8   0x00000200`


## Lost Fleet

Pre-Hunter gems
```
0x00071e10   0xffffffff   32
0x00071e14   0xfff5feff   29
0x00071e18   0xefffdfef   29
0x00071e1c   0xffffffff   32
0x00071e20   0xffffffff   32
0x00071e24   0xfffffe8f   28
0x00071e28   0x0000040f    5
0x00071e2c   0x00004202    3
```

Post-Hunter gems
```
0x00071e10   
0x00071e14   
0x00071e18   
0x00071e1c   
0x00071e20   
0x00071e24   
0x00071e28   0xeffffbf0   26
0x00071e2c   0x00003839    7  -> 223
```

River life bottle
`0x00071e18   0x00000010`

Skateboarding life bottle
`0x00071e2c   0x00000400`

Strong Chest 1
`0x00071e14   0x00080000`

Strong Chest 2
`0x00071e14   0x00000100`

Strong Chest 3
`0x00071e24   0x00000100`

Strong Chest 4
`0x00071e24   0x00000040`


## Fireworks Factory

Pre-Agent 9
```
0x00071e30   0xfff7dfff   30
0x00071e34   0xfffbdfff   30
0x00071e38   0xfffdefff   30
0x00071e3c   0xfffff47c   26
0x00071e40   0xfaffefff   29
0x00071e44   0x00000000
0x00071e48   0xfffffe00   23
0x00071e4c   0x01ffffff   25
```

Agent 9
```
0x00071e30   
0x00071e34   
0x00071e38   
0x00071e3c   
0x00071e40   
0x00071e44   0xfffeffff   31
0x00071e48   0x000001ff    9  -> 233
0x00071e4c   
```

Strong Chest 1
`0x00071e30   0x00002000`

Strong Chest 2
`0x00071e30   0x00080000`

Agent 9 Life Bottle
`0x00071e44   0x00010000`

Hard Life Bottle
`0x00071e34   0x00002000`

## Charmed Ridge

Pre-Moneybags
```
0x00071e50   0x002007ff   12
0x00071e54   0x00000038    3
0x00071e58   0x00e040e0    7
0x00071e5c   0x081f7040   10
0x00071e60   0x00500078    6
```

Post-Moneybags
```
0x00071e50   0xffc7f800   18
0x00071e54   0xe1efffc7   24
0x00071e58   0xff1fbf1d   24
0x00071e5c   0xf7e08f87   19
0x00071e60   0xff087e04   16
0x00071e64   0xfffffffd   31
0x00071e68   0x0000001f    5   -> 175
```

? Bottle
`0x00071e54   0x00100000`

Fireworks Bottle 1
`0x00071e58   0x00000002`

Fireworks Bottle 2
`0x00071e60   0x00000100`

Fireworks Bottle 3
`0x00071e60   0x00040000`

Fireworks Bottle 4
`0x00071e60   0x00020000`

Fireworks Bottle 5
`0x00071e60   0x00008000`

Fireworks Bottle 6
`0x00071e60   0x00000002`

Fireworks Bottle 7
`0x00071e60   0x00010000`

Strong Chest
`0x00071e50   0x00080000`

Headbash Chest
`0x00071e64   0x00000002`

Life Bottle 1
`0x00071e54   0x04000000`

Life Bottle 2
`0x00071e54   0x08000000`


## Honey Speedway

Gems
```
0x00071e70   0xffffffff
```


## Bentley's Outpost

Gems
```
0x00071e90   0xffffffbf   31
0x00071e94   0xd3fffb9f   26
0x00071e98   0x7dffff7f   29
0x00071e9c   0x00ffff7f   23  -> 109
```

Strong Chest 1
`0x00071e98   0x02000000`

Strong Chest 2
No spot in memory, like several in Midday

Strong Chest 3
`0x00071e94   0x20000000`

Strong Chest 4
`0x00071e94   0x00000400`

Strong Chest 5
`0x00071e9c   0x00000080`

Strong Chest 6
`0x00071e94   0x04000000`

Strong Chest 7
`0x00071e94   0x08000000`

Strong Chest 8
No spot in memory

Strong Chest 9
`0x00071e90   0x00000040`

Strong Chest 10
`0x00071e98   0x80000000`


## Starfish Reef
```
0x00071ed0   0x001c0000    3
0x00071ed4   0x1017e081   10
0x00071ed8   0x100ff000    9
0x00071edc   0x900001fc    9
0x00071ee0   0xbe000040    7
0x00071ee4   0x3000007e    8
0x00071ee8   0x01800040    3
0x00071eec   0x00003120    4  -> 53
```


## Midnight Mountain

Gems
```
0x00071ef0   0xfffffdff   31
0x00071ef4   0xfe00003f   13
0x00071ef8   0xffffffc3   28
0x00071efc   0xfffffff7   31
0x00071f00   0x00000003    2  -> 105
```

Headbash Chest 1
`0x00071efc   0x00000008`

Headbash Chest 2
`0x00071ef0   0x00000200`

Zoe Bugbot
`0x00071ef8   0x00000004`

Zoe SBR
`0x00071ef4   0x00000800`


## Crystal Islands

Pre-Moneybags
```
0x00071f10   0xfdfc00ff   21
0x00071f14   0x0118003f    9
0x00071f18   0xc1cfc008   12
0x00071f1c   0xffffbfdf   30
0x00071f20   0x00003fff   14
```

Post-Moneybags
```
0x00071f10   0x0003ff00   10
0x00071f14   0x86e1fec0   16
0x00071f18   0x3e303fe7   19
0x00071f1c   0x00004000    1
0x00071f20   0xffffc000   18
0x00071f24   0xffffffff   32
0x00071f28   0x0077f0ff   18
0x00071f2c   0x0000003e    5  -> 205
```

Headbash Chest
`0x00071f10   0x02000000`

Key Chest
`0x00071f14   0x00000100`

Fireworks Bottles
```
0x00071f14   0x78000000
0x00071f18   0x00000010
```

Strong Chests
`0x00071f28   0x03880000`


## Desert Ruins

Pre-Moneybags
```
0x00071f30   0xff603fff   24
0x00071f34   0x377df9ff   25
0x00071f38   0x80f8fe1a   16
0x00071f3c   0xc3ffe101   17
0x00071f40   0x0000000f    4
```

Post-Moneybags
```
0x00071f30   0x00878000    5
0x00071f34   0x88000600    4
0x00071f38   0x600301e5   10
0x00071f3c   0x0000003e    5
0x00071f40   0xe01ffff0   20
0x00071f44   0x1fe0003f   14   -> 144
```

Headbash Chest 1
`0x00071f34   0x00020000`

Headbash Chest 2
`0x00071f34   0x00800000`

Key Chest
`0x00071f30   0x00004000`

Life Bottle Outside
`0x00071f30   0x00080000`

Life Bottle Inside
`0x00071f30   0x00100000`

Strong Chest 1
`0x00071f44   0x40000000`

Strong Chest 2
`0x00071f44   0x80000000`


## Haunted Tomb

Gems
```
0x00071f50   0xffffffbf   31
0x00071f54   0xffffffff   32
0x00071f58   0xfdefffff   30
0x00071f5c   0x2be7bdde   22  -> 115
```

Life Bottle
`0x00071f50   0x00000040`


## Dino Mines

Pre-Agent 9
```
0x00071f70   0xff7fffff   31
0x00071f74   0xeffffeff   30
0x00071f78   0xfd79afff   26
0x00071f7c   0x3fefbf7d   26
```

Post-Agent 9
```
0x00071f70   
0x00071f74   
0x00071f78   
0x00071f7c   
0x00071f80   0x00000000
0x00071f84   0x7d000300    8
0x00071f88   0xf8071de7   18
0x00071f8c   0x0000001e    4  -> 143 - this does not match the community spreadsheet count
```

Life Bottle
`0x00071f74   0x00000100`

Headbash Chest 1
`0x00071f70   0x00800000`

Headbash Chest 2
`0x00071f74   0x10000000`

Basket 1 (single gem)
`0x00071f84   0x80000000`

Basket 2
`0x00071f88   0x00000008`

Basket 3
`0x00071f84   0x02000000`


## Harbor Speedway

Gems
```
0x00071f90   0xffffffff
```


## Agent 9's Lab

Gems
```
0x00071fb0   0xf7ebffff   29
0x00071fb4   0xfffffbff   31
0x00071fb8   0xc81fdfff   23
0x00071fbc   0xeffe0203   17
0x00071fc0   0x00000f81    6   -> 106
```

Strong Chest 1
`0x00071fb0   0x08000000`

Strong Chest 2
`0x00071fb8   0x00002000`

Multi Gem Basket
`0x00071fb4   0x00000400`

Strong Chest 3
`0x00071fb0   0x00100000`

Strong Chest 4
`0x00071fb0   0x00040000`


## Bugbot Factory

Gems
```
0x00071ff0   0x00002012   3
0x00071ff4   0x7be00750  14
0x00071ff8   0xb00003f0   9
0x00071ffc   0x00e74002   8
0x00072000   0x00863200   6
0x00072004   0x00000050   2   -> 42
```
