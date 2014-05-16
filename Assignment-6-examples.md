
**First Example**

*level_definition.txt*
```
START_LEVEL
level_name:Square Moon
ball_velocities:45,500
background:image(background_images/night.jpg)
paddle_speed:650
paddle_width:160
block_definitions:definitions/moon_block_definitions.txt
blocks_start_x:25
blocks_start_y:80
row_height:100
num_blocks:4
START_BLOCKS
--ll--
--ll--
END_BLOCKS
END_LEVEL
```
*moon_block_definitions.txt*
```
# block definitions
bdef symbol:l width:100 height:100 hit_points:3 fill-3:color(RGB(244,248,129)) fill-2:color(RGB(205,208,112)) fill-1:color(RGB(154,157,84))

# spacers definitions
sdef symbol:- width:30

```
*result*
![Square Moon Screenshot](square_moon.png)


