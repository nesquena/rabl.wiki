RABL allows for varying levels of flexibility depending on the needs of an API. The most extreme of this flexibility is constructing responses not based on a record at all:

```ruby
object false # uses no record

node(:message) { "..." }
node(:data) do
  @objects.map { |o| { :name => o.name } }
end
node(:meta) { "..." }
```

Returns:

```js
{
  message: "...",
  data: [{"name" : "foo" }],
  meta: "..."
}
```

You can also use RABL partials for much more powerful customization:

```ruby
object false # uses no record

node(:message) { "..." }
node(:data) do
  partial("rabl/template", :object => @objects)
end
node(:meta) { "..." }
```

Also take a look at [Using Layouts](https://github.com/nesquena/rabl/wiki/Using-Layouts) in RABL.