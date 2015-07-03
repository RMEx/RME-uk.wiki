RME's additions to RPGMaker (local variables, tags and more expressivity with local switchs) raise a problem concerning events' triggering.

Indeed, events' triggering conditions are restricted to variables and switches use. We can regret the lack of an `If script` condition, in triggering conditions. To answer these kind of problems, RME provides a mecanism to define customized triggering conditions which will evaluates any valid Ruby expression (thus, allowing to verify any variable, local variable, switch or RME's command returning a boolean, and causing a map's refresh).

### Adding a condition to a customized trigger
Triggering's conditions have to be unique for each event's page and being imperatively the first age's event command. The command looks like that: `trigger{here_is_the_condition}`.
For instance: `trigger{V[10] > 7}` is a trigger that will be executed once the variable n°10 is strictly above 7.

#### Combinations of several conditions
As we can define only one customized trigger per page, it is obviously possible to combine expressions thanks to logical operators (mentionned [here](https://github.com/RMEx/RME/wiki/Switches-and-variables)).

#### Relation with initial triggering conditions
If there is already a initial triggering condition (defined in RPGMaker), both will be combine and linked with an `and`.

#### Ignoring the initial triggering condition
By default, a customized trigger will add up with the initial trigger, but it is also possible to ignore the initial trigger using the command `ignore_left{condition}`, instead of `trigger`. This is not worth in "casual" events, but you might see its usefulness in other pages.

##### Referencing the reciever's ID
Using `trigger{|id| ... }` or `ignore_left{|id| ... }` you will be able to get access to the current event's (the event where this trigger is defined) ID, through the variable `id`.