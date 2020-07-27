# All GraphicsObject functions:

```python
draw(graphwin=None, _internal_call=False)
```

```python
undraw(set_blinking=False)
```

```python
redraw()
```

```python
destroy()
```

### Layering Functions

```python
move_up_layer(layers=1)
move_down_layer(layers=1)
```

```python
set_layer(layer=0)
```

```python
set_clickable(clickable=True)
```

```python
set_draggable(draggable_x=True, draggable=None, callback_x=None, callback_y=None)
```

```python
set_draggable_x(draggable=True, callback=None)
set_draggable_y(draggable=True, callback=None)
```

```python
set_selected(selected=True)
```

```python
set_fill(colour)
```

```python
set_outline(colour)
```

```python
set_outline_width(width)
```

```python
set_cursor(cursor="arrow")
```

### Obstacle Functions

```python
add_obstacle(obj)
```

```python
add_obstacle(obstacles, destroy_previous=True)
```

```python
remove_obstacle(obj)
```

```python
clear_obstacles()
```

```python
copy_obstacles_from(other, create_copy=True)
```

```python
draw_obstacles()
```

```python
undraw_obstacles()
```

```python
enable_obstacles()
```

```python
disable_obstacles()
```

```python
set_enabled_obstacles(enabled=True)
```

```python
toggle_obstacles_enabled()
```

### Movement Bounds Functions

```python
set_movement_bounds(obj, allow_looping_x=False, allow_looping_y=False)
```

```python
set_allow_movement_looping(allow_looping_x=False, allow_looping_y=False)
```

```python
add_movement_line(obj)
```
### Movement Line Functions

```python
set_movement_lines(lines, destroy_previous=True)
```

```python
remove_movement_line(obj)
```

```python
clear_movement_lines()
```

```python
copy_movement_lines_from(other, create_copy=True)
```

```python
draw_movement_lines()
```

```python
undraw_movement_lines()
```

```python
enable_movement_lines()
```

```python
disable_movement_lines()
```

```python
set_enabled_movement_lines()
```

```python
toggle_movement_lines_enabled()
```

### Movement Functions

```python
move(dx, dy, align="center")
```

```python
move_y(dy, align="center")
```

```python
move_x(dx, align="center")
```

```python
move_to(x, y, align="center")
```

```python
move_to_y(y, align="center")
```

```python
move_to_x(x, align="center")
```

```python
move_to_point(p, align="center")
```

```python
move_forward(d, collision_callback=None)
```

```python
move_backward(d, collision_callback=None)
```

```python
move_left(d, collision_callback=None)
```

```python
move_right(d, collision_callback=None)
```

```python
rotate(dr, sampling="bicubic", center=None)
```

```python
set_rotation(r, sampling="bicubic", center=None)
```

```python
skew_x(scale, sampling="bicubic", align="center")
```

```python
skew_y(scale, sampling="bicubic", align="center")
```

```python
skew_xy(x_scale, y_scale=None, sampling="bicubic", x_align="center", y_align="center")
```

```python
skew(scale, sampling="bicubic", align="center", skew_x=True, skew_y=True)
```

### Animation Functions

```python
animate_blinking(interval, animate=True, blink_graphic=None, number_of_blinks=None)
```

**All Animation** `easing` **arguments default to** `ease_linear()` unless otherwise mentioned
<br>
**All Animation** `duplicates_metric` **arguments default to** `("Time", "Initial", "Change")`
<br>
**All Animation** `allow_duplicate` **arguments default to** `True`

#### Gliding Animations
```python
glide(dx, dy, time, easing_x, easing_y=None, allow_duplicate, duplicates_metric)
```

```python
glide_x(dx, time, easing, allow_duplicate, duplicates_metric)
```

```python
glide_y(dy, time, easing, allow_duplicate, duplicates_metric)
```

```python
glide_to(x, y, time, easing_x, easing_y=None, allow_duplicate, duplicates_metric)
```

```python
glide_to_x(x, time, easing, allow_duplicate, duplicates_metric)
```

```python
glide_to_y(y, time, easing, allow_duplicate, duplicates_metric)
```

```python
glide_to_point(p, time, easing_x, easing_y, allow_duplicate, duplicates_metric)
```

#### Rotating Animations
```python
animate_rotate(dr, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_rotation(r, time, easing, allow_duplicate, duplicates_metric)
```

#### Colour Animations

```python
animate_change_fill(colour_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_fill(end_colour, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_change_outline(colour_outline, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_outline(end_colour, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_change_outline_width(width_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_outline_width(width_change, time, easing, allow_duplicate, duplicates_metric)
```

#### Skewing Animations

```python
animate_skew_x(skew_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_skew_y(skew_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_skew(skew_change_x, skew_change_y, time, easing_x, easing_y=None, allow_duplicate, duplicates_metric)
```

#### Image Specific Animations

```python
animate_change_contrast(contrast_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_contrast(contrast, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_change_blur(blur_change, time, easing, allow_duplicate, duplicates_metric)
```

```python
animate_set_blur(blur, time, easing, allow_duplicate, duplicates_metric)
```

### Getter Functions

```python
get_width()
get_height()
```

```python
get_size()
```

```python
get_anchor()
```

```python
get_x_pos()
get_y_pos()
```

```python
get_cursor()
```

```python
get_config_options()
```

```python
get_fill()
get_outline()
get_outline_width()
```

```python
get_x_skew()
get_y_skew()
```

```python
get_skew()
```

```python
get_rotation()
```

```python
get_layer()
```

```python
get_obstacles()
```

```python
get_movement_looping()
```

```python
get_movement_bounds()
```

```python
get_tag()
```

```python
is_x_looping_allowed()
```

```python
is_y_looping_allowed()
```

```python
check_is_gliding()
check_is_rotating()
check_is_animating_fill()
check_is_animating_outline()
check_is_animating_outline_width()
check_is_skewing()
check_is_animating_contrast()
check_is_animating_blur()
check_is_blinking()
check_is_animating()
```

```python
gliding_time_left()
rotating_time_left()
animating_fill_time_left()
animating_outline_time_left()
animating_outline_width_time_left()
skewing_time_left()
animating_contrast_time_left()
animating_blur_time_left()
```


### Static Functions
```python
get_layer_objects(layer=0)
```

```python
get_tagged_object(tag)
```

```python
check_animation_exists(animations, check_animation, duplicates_metric=("Time", "Initial", "Change"))
```


