## Presentation
The main idea behind this is that on a map, we can have turrets and NPC (Non Playable Characters). Turrets can aim to both NPCs and the hero et if these last ones are to close from the turret, they can be shot. Let's suppose that the perimeter equals 2 tiles. The main problem is that both turrets and NPCs are dynamically invoked and we can't know how many turrets and NPCs are on the map.

The event n°1 will be called `allied` and the event n°2 will be call `tower`.

## Global structure
Turrets and NPCs events will simply be clones of two events stored iin another map. In this other map, the event n°1 will be the default NPC, whose only behaviour will be to walk in randoom directions (or following the hero :)), and the event n°2 will be the turret. We will see its code later.

### Events invocation
Once on the map, we have to invoke events. We will invoke, for instance, 4 or 5 allies and 2 turrets. In order to do that, we will create an automatic event (because we can't invoke events in an event in parallel process which loops) and we create the following commands:

```ruby
Call Script : invoke_event(33, 1, fresh_event_id, 1, 1)
              invoke_event(33, 1, fresh_event_id, 1, 2)
              invoke_event(33, 1, fresh_event_id, 1, 3)
              invoke_event(33, 1, fresh_event_id, 1, 4)
              invoke_event(33, 1, fresh_event_id, 1, 5)
              invoke_event(33, 1, fresh_event_id, 1, 6)

              invoke_event(33, 2, fresh_event_id, 5, 6)
              invoke_event(33, 2, fresh_event_id, 11, 4)

Delete the event
```

`fresh_event_id` command guarantees that no other event has the same ID. We place the 6 allies and the 2 turrets. The map where is located my two events is the map n°`33`.

### Turrets behaviour
Now, we will design the behaviour of our turrets. To do so, we head to the map n°33 and we edit the code of the event corresponding to turrets (Event n°2). First of all, we put them in parallel process.
Then we will consider the "attacking part" of turrets. Firstly, we need to find an event that the turret can attack. In order to do that, we use the selector `once_event` ([described here](Sélecteurs-d'évènements#selecteurs-pour-un-seul-%C3%A9v%C3%A8nement)):

```ruby
SV[1] =
  once_event{|id|
      squares_between(me, id) <= 2 and
     (event_name(id) == "allied" or id == 0)
  }
```
We ask this selector to find an event where the distance between it and the turret is less than 2 tiles (`me` refers to the current event, so the turret in that case), and whose name is "allied" or it's ID equals 0 (hero's case).
Giving us the following event code:

![ma](http://www.biloucorp.com/BCW/Nuki/RME/MA.png)

And... that's... all ! Each time an event ("allied" or hero) come in the turret's perimeter, a message will be displayed in the console:

![ma](http://www.biloucorp.com/BCW/Nuki/RME/MA2.gif)