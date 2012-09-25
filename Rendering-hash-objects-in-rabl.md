If you want to use rabl and all you have is a hash:

```ruby
@user = { :name => "Bob", :age => 27, :year => 1976 }
```

then you need to first turn the hash into an object that supports dot notation:

```ruby
@user = OpenStruct.new({ :name => "Bob", :age => 27, :year => 1976 })
```

and then within a RABL template treat the OpenStruct as any other object:

```ruby
object @user
attributes :name, :age, :year
```