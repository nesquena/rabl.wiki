There have been a few issues with RABL integrated into a Rails Engine. Check out the [primary issue](https://github.com/nesquena/rabl/issues/339#issuecomment-10262872) here. 

In short, RABL does not appear to be loaded properly when the dependency stems from an engine. To fix this you can add an explicit require in initializers:

```ruby
# config/initializers/rabl.rb

require 'rabl'
```

or add rabl to your application Gemfile:

```ruby
# Gemfile

gem 'rabl'
```

If you have any other information regarding engines and RABL, please add that here.