There are a few ways to re-use templates:

## Partial

Partial is used to access the representation of another object for use in `node`:

```ruby
object @post

node :categories do |post|
  post.categories.map { |category| partial("categories/show", :object => category) }
end
```

## Extends

Extends is used to inherit from another template:

```ruby
object @post

child :categories do
  extends "categories/show"
end
```

Check out: https://github.com/nesquena/rabl/issues/17

