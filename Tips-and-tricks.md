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