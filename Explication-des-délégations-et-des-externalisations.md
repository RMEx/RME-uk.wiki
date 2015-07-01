Dans cette section, nous allons évoquer deux concepts permettant, dans certains cas, de diminuer fortement votre nombre de ligne. Il s'agit des délégations, pour déléguer à un attribut, une méthode, et des externalisations, pour importer un objet Callable comme une méthode de la classe.

## Délégation
La délégation consiste à déléguer, au sein d'une classe, une méthode pointée par une instance. Par exemple, imaginons ces deux classes : 

```ruby
# Représente un simple véhicule capable 
# de klaxonner
class Vehicule
  def klaxonner
    p "Pouuuuuet Pouuuuuuet"
  end
end

# Humain conduisant 
class Conducteur 
  def initialize
    @vehicule = Vehicule.new
  end
end
```

> Comment faire pour que le conducteur puisse klaxonner? 

Il existe plusieurs manières. La première serait de rendre l'attribut `@vehicule` accessible, au moyen de `attr_reader`. Et il suffirait de faire `monInstanceDeConducteur.vehicule.klaxonner`. Ou alors créer une méthode qui appellerait la méthode klaxonner du véhicule. Par exemple : 

```ruby
# Humain conduisant 
class Conducteur 
  def initialize
    @vehicule = Vehicule.new
  end
  def klaxonner
    @vehicule.klaxonner
  end
end
```
### Usage des delegates
Le SDK de RME propose une alternative tout de même plus élégante. Il s'agira de spécifier, directement dans la classe que l'on délègue la méthode klaxonner à une instance pointée. Sa forme est :  
`delegate :attribut, :methode_pointée`

```ruby
# Humain conduisant 
class Conducteur 
  delegate :@vehicule, :klaxonner
  def initialize
    @vehicule = Vehicule.new
  end
end
```
A l'usage, il est possible de faire : `instanceDeConducteur.klaxonner`.
Il est possible d'ajouter un paramètre à la méthode `delegate` qui changera le nom de la méthode au moment de la délégation. Par exemple : 


```ruby
# Humain conduisant 
class Conducteur 
  delegate :@vehicule, :klaxonner, :faire_pouetpouet
  def initialize
    @vehicule = Vehicule.new
  end
end
```
Qui s'utilisera de cette manière : `instanceDeConducteur.faire_pouetpouet`.  
Bien sûr, il est possible de pointer vers une méthode plutôt qu'un attribut. Par exemple, ce code est aussi valide : 

```ruby
# Humain conduisant 
class Conducteur 
  attr_reader :vehicule
  delegate :vehicule, :klaxonner
  def initialize
    @vehicule = Vehicule.new
  end
end
```

### Déléguer les accesseurs et les mutateurs
Il arrive que parfois, il faille déléguer les accesseurs et les mutateurs. C'est le cas, notamment pour une extension de la classe Viewport. 
> Imaginons que nous voulions accéder directement aux propriétés du `Rect` qui positionne un Viewport, sans passer par l'attribut `rect`. Pour qu'il soit plus facile à manipuler. Avec ce que nous venons de voir, nous pourrions facilement proposer ceci : 

```ruby
# Extension de la classe Viewport
class Viewport 
  delegate :rect, :x
  delegate :rect, :x=
  delegate :rect, :y
  delegate :rect, :y=
  delegate :rect, :width
  delegate :rect, :width=
  delegate :rect, :height
  delegate :rect, :height=
end
```
Cependant, c'est un peu trop redondant à mon goût, c'est pour ça que RME est doté d'une généralisation sur les accesseurs et les mutateurs : 

```ruby
# Extension de la classe Viewport
class Viewport 
  delegate_accessor :rect, :x
  delegate_accessor :rect, :y
  delegate_accessor :rect, :width
  delegate_accessor :rect, :height
end
```
Cette méthode délègue la méthode `attribut` et `attribut=`. Pour ceux qui trouvent encore ceci trop redondant, vous pouvez vous servir des tableaux pour raccourcir encore plus ce code (cependant, je trouve ça trop illisible) : 

```ruby
# Extension de la classe Viewport
class Viewport 
  [:x, :y, :width, :height].each do |attr|
    delegate_accessor :rect, attr
  end
end
```

#### Aperçu général

```ruby
# Extension de la classe Viewport

# Sans les délégates (et encore, là je fais tout en une seule ligne ;) )
class Viewport
  def x;          rect.x;           end
  def y;          rect.y;           end 
  def width;      rect.width;       end
  def height;     rect.height;      end 
  def x=(v);      rect.x = v;       end
  def y=(v);      rect.y = v;       end
  def width=(v);  rect.width = v;   end
  def height=(v); rect.height = v;  end
end

# Avec délégate
class Viewport 
  delegate :rect, :x
  delegate :rect, :x=
  delegate :rect, :y
  delegate :rect, :y=
  delegate :rect, :width
  delegate :rect, :width=
  delegate :rect, :height
  delegate :rect, :height=
end

# Avec délégate_accessor
class Viewport 
  delegate_accessor :rect, :x
  delegate_accessor :rect, :y
  delegate_accessor :rect, :width
  delegate_accessor :rect, :height
end

# De manière très courte
class Viewport 
  [:x, :y, :width, :height].each do |attr|
    delegate_accessor :rect, attr
  end
end
```

## Externalisation
L'externalisation est moins pratique (ou en tout cas moins utilisée) que la délégation. Elle consiste à transformer un objet qui peut être appelé au moyen de `call`, soit les `lambdas`, les `Procs` et les `Methods` en une méthode de la classe qui l'externalise. Voici quelques exemples : 

```ruby
module Win32API 
  # Méthode pour renvoyer la position x, y dans un buffer
  # de la souris 
  GetCursorPos = self.new('user32', 'GetCursorPos', 'p',  'i')
end

# Classe qui importe cette méthode 
class Souris
  # Importation de la méthode
  externalize Win32API::GetCursorPos, :get_cursor_position
  # La classe Souris possède maintenant une méthode get_cursor_position
end

# Autre exemple avec une lambda qui renvoie le carré d'un nombre
TEST = lambda{|x| x*x}
class Fixnum
  class << self
    externalize TEST, :square
  end
end
# On peut maintenant utiliser Fixnum.square(x) qui renverra x*x
``` 
Concrètement, dans RME, généralement, on ne se sert des externalisations que pour séparer les constantes qui pointent vers des appels de `Win32API` et produire une conversion en méthode.

## Isolation du code
Voici la portion de code correspondant à l'insertion des Délégations et des Externalizations, il suffit de l'insérer dans un projet pour bénéficier de ces outils. (Si vous travaillez sur RME, ils sont déjà inclus et il n'est pas nécéssaire de les répéter):

```ruby

#==============================================================================
# ** Object
#------------------------------------------------------------------------------
#  The superclass of all classes. Defines the general behavior of objects.
#==============================================================================

class Object

  #--------------------------------------------------------------------------
  # * Eigenclass
  #--------------------------------------------------------------------------
  class << self

    #--------------------------------------------------------------------------
    # * Dynamic definition
    #--------------------------------------------------------------------------
    def dynlink(name, &block); send(:define_method, name, block); end
    private :dynlink

    #--------------------------------------------------------------------------
    # * Define method as delegator instance method with an optional alias name 
    # * m_alias. Method calls to alias will be delegated to accessor.method.
    #--------------------------------------------------------------------------
    def delegate(obj, method, m_alias = method)
      dynlink(m_alias) do |*args|
        instance = (obj[0] == "@") ? 
          instance_variable_get(obj) :
          send(obj)
        instance.send(method, *args)
      end
    end

    #--------------------------------------------------------------------------
    # * Delegate attr_accessor
    #--------------------------------------------------------------------------
    def delegate_accessor(obj, field)
      delegate(obj, field)
      delegate(obj, "#{field}=")
    end

    #--------------------------------------------------------------------------
    # * Import Callable as a method
    #--------------------------------------------------------------------------
    def externalize(obj, m_alias)
      dynlink(m_alias) do |*args|
        obj.call(*args)
      end
    end

  end # End of Object.self
end
```
Ce code est évidemment libre d'usage.