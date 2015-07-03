We are often wanting to execute an event at specific maps' loading. RME provides a handy system to execute a commands' series when one given map is loaded.

In order to do that, you only have to create a blank script (that you can name `Map Onload Events` for instance) under RME's ones, in the scripts' editor. That is in this script that you will be able to write events that will be executed at map's launch. For instance:

```ruby
map_onload(1) do
   # Here you can use every RME's command that you want
end
```

At map n°1's loading, every command stated between `do` and `end` will be executed. You are able to write as many `map_onload` as you want.

Assuming that we want to:
	* show a parallax and a light effect at map n°2's loading,
	* set the variable n°19 to 27 at map n°3's loading.
```ruby
map_onload(2) do
   parallax_show(1, "panorama_map2", 100)
   picture_show(10, "effet_lumiere", 0, 0)
end

map_onload(3) do
   V[19] = 27
end
```

### Multiple selection of maps
We are also able to generalize a behaviour for several maps at once. For instance::
```ruby
map_onload(1,2,3,4,5) do
   V[2] = player_x
   V[3] = player_y
end
```
This will respectively set the variables n°2 and n°3 to the player's x and y coordinates, each time one of the maps n°1, n°2, n°3, n°4 or n°5 is loaded.

### Selecting all maps
RME provides a selector: `:all` that points on every maps. For instance:
```ruby
map_onload(:all) do
   pictures_clear
   parallaxes_clear
end
```
This will clear (delete) all pictures and parallaxes for every map's load.

### Notes about priorities
We can call as may `map_onload` as we want. Thus, this series of commands is pretty valid:
```ruby
map_onload(1) do
   pictures_clear
end
map_onload(1) do
   parallaxes_clear
end
```
However, that's **always** the first `map_onload` described that will be first executed. In the other hand, `map_onload(:all)` will always be executed **the very first**.

### Continuous events
Beyond executing a series of commands at map's loading, it is also possible to execute a series of commands in parallel during the map's execution thanks to the command `map_onprogress`. For instance:
```ruby
map_onload(:all){
   picture_show(20, "cursor")
}
map_onprogress(:all){
   V[1] = mouse_x
   V[2] = mouse_y
   picture_move(20, V[1], V[2], 100, 100, 1, false)
}
```
The picture named "cursor" will be displayed at map's loading. Then, in parallel, mouse's coordinates will be put into variables n°1 and n°2, and the "cursor"'s picture will be moved to these coordinates.