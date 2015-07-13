In this section, we will evoke two concepts allowing, in certain cases, to drastically reduce your number of lines. These concepts are delegations (to deletage an attribute, a method) and externalizations (to import a Callable object as class's method).

## Delegation
Delegation consists in delegating, within a class, a method pointed by an instance. For instance, let's take a look at these two classes:

```ruby
# Represents a simple vehicule which is
# able to honk
class Vehicule
  def honk
    p "Pouuuuuet Pouuuuuuet"
  end
end

# Human who drives some vehicule
class Driver
  def initialize
    @vehicule = Vehicule.new
  end
end
```

> How to make the conductor honking its vehicule ?

Several ways exist. The first one will be to put the `@vehicule` attribute accessible from outside the class thanks to `attr_reader`. Then we will only have to do: `myInstanceOfDriver.vehicule.honk`. Another will be to define a method which will call the `honk` method of the `@vehicule` attribute; like this:

```ruby
# Human who drives some vehicule
class Driver
  def initialize
    @vehicule = Vehicule.new
  end
  def honk
    @vehicule.honk
  end
end
```
### Use of delegations
RME's SDK provides an to do this thing in more elegant way. Actually we will specify, directly inside the class, that the `honk` method will be delegated to a pointed instance. The syntax is the following:
`delegate :attribute, :pointed_method`

```ruby
# Human who drives some vehicule
class Driver
  delegate :@vehicule, :honk
  def initialize
    @vehicule = Vehicule.new
  end
end
```
In use, you will be able to do this: `myInstanceOfDriver.honk`.
It is also possible to add a third paramater to the `delegate` method that will change the name of the method when it will be delegated. For instance:


```ruby
# Human who drives some vehicule
class Driver
  delegate :@vehicule, :honk, :make_some_noise
  def initialize
    @vehicule = Vehicule.new
  end
end
```
Which we be used like this: `myInstanceOfDriver.make_some_noise`.
Of course, it also possible to point towards a method rather than an attribute. The following code is also valid.

```ruby
# Human who drives some vehicule
class Driver
  attr_reader :vehicule
  delegate :vehicule, :honk
  def initialize
    @vehicule = Vehicule.new
  end
end
```

### Delegating getters and setters
Sometimes it happens that we need to delegate getters and setters. That's especially the case for one of Viewport's extension.
> Let's imagine that we want to retrieve the property of the `Rect` which positions a `Viewport`, without having to use the `rect` attribute. In order to be handier, with what we have previously seen, we could easily do something like that:

```ruby
# Viewport's class extension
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
However, that's quite redundant ! That's why RME provides a generalization about getters and setters:

```ruby
# Viewport's class extension
class Viewport
  delegate_accessor :rect, :x
  delegate_accessor :rect, :y
  delegate_accessor :rect, :width
  delegate_accessor :rect, :height
end
```
This method delegate the method `attribute` (reader/getter) and `attribute=` (writter/setter). For those of you who consider this still redundant, you can use arrays in order to shorten even more the code (however, that's a bit unreadable):

```ruby
# Viewport's class extension
class Viewport
  [:x, :y, :width, :height].each do |attr|
    delegate_accessor :rect, attr
  end
end
```

#### Global preview

```ruby
# Viewport's class extension

# Without delegations (and even there each methods
# are defined on one line)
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

# With delegations (delegate)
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

# With delegate_accessor
class Viewport
  delegate_accessor :rect, :x
  delegate_accessor :rect, :y
  delegate_accessor :rect, :width
  delegate_accessor :rect, :height
end

# The short way
class Viewport
  [:x, :y, :width, :height].each do |attr|
    delegate_accessor :rect, attr
  end
end
```

## Externalization
Externalization is less handy (or less used) than delegation. It mainly consists in transforming an object thanks to `call`, whether `lambdas`, `Procs` and `Methods` as a method of the class which externalize it. Here are some examples:

```ruby
module Win32API
  # Method to return the x,y position in the mouse's buffer
  GetCursorPos = self.new('user32', 'GetCursorPos', 'p',  'i')
end

# Class which imports this method
class Mouse
  # Method's importation
  externalize Win32API::GetCursorPos, :get_cursor_position
  # The Mouse class has from now on a method get_cursor_position
end

# Other example with a lambda that return the square of a number
TEST = lambda{|x| x*x}
class Fixnum
  class << self
    externalize TEST, :square
  end
end
# From now on, we can use Fixnum.square(x) which will return x*x
```
Concretely, in RME, we mainly used externalizations only to separate constants which are pointing towards `Win32API`'s calls and in order to convert it into a method.

## Code's isolation
Here is the code's portion corresponding the the insertion of Delegations and Externalizations. If you want to use these tools without RME (it is already included with RME), you can insert it into your project.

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
This code is obviously free of use.