Les labels et les labels locaux **fonctionnent exactement** comme les variables et les variables locales à la différence que leur identifiant (l'identifiant de variable dans le cas des labels locaux) sont référencés par des symboles (un mot commençant par `:`, par exemple `:truc`, `:chevre`, `:point_de_vie`) et non par des nombres. 

## Syntaxe 
*   `L[:symbol]` : Accès au label `:symbol`
*   `L[:symbol] = 10` : Donne 10 comme valeur au label `:symbol`
*   `SL[:symbol]` : Accès au label local `:symbol`
*   `SL[id_map, id_event, :symbol]` : Pour un accès complet
*   `SL[id_map, id_event, :symbol] = 45`

> De mon point de vue (Nuki), les symboles ne servent vraiment à rien mais c'est un ajout de **Raho**, donc blâmez le lui pour cette features parfaitement *useless*.
