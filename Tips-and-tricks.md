### How to output some random, not directly related items:
Say you want to return a few things, for example a proper data item, and also a status code and message. You don't want to create an object just to hold these items for the output view, but instead just use them all directly in the output view.
To do this, make the objects instance variables, like usual, eg:
```ruby
@foo = "bar"
@pop = 123
```
Then use the "object false" facility in the RABL template, like so:
```ruby
object false
node(:foo) { @foo }
node(:pop) { @pop }
```
If @foo is a more complex object, I wonder how you can just specific which of its attributes to use - perhaps thats the nested/partial stuff, must investigate further...

### How to use any object for the view, not just ORM specific ones:
You want to use a non-ORM object in the view, but just using any old does not quite work with RABL (at least for now), but if acceptable a few tweaks to your object can make it RABL friendly.
```ruby
class Thing < Struct.new(:foo, :pop)
   def initialize(h)
     super *h.values_at(*self.class.members.map {|s| s.intern})
   end

  def valid?; true; end
end
```
Which can then be used like so in the controller:
```ruby
@thing2 = Thing.new(:foo => "boo", :pop => 987)
```
And as a usual object in the view:
```ruby
object @thing2
attributes :foo, :pop
```
I wonder if just adding the **valid?** method is sufficient to make an object RABL friendly...
