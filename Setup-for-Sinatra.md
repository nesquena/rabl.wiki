Setting up RABL on Sinatra is easy. In fact it's as easy as 1..2..3

###Step 1. 
Install the gem 

```ruby
gem install sinatra
```

###Step 2. 

Set up your sinatra app to support RABL:
```ruby
require 'rubygems'
require 'sinatra'
require 'rabl'
require 'active_support/core_ext'
require 'active_support/inflector'
require 'builder'

# Register RABL
Rabl.register!

# Render RABL
get "/" do
  render :rabl, :index, :format => "json"
end
```

###Step 3. 
Now just add a template of type .rabl to match your controller action. For instance in this case the name of the template in the view/api/tours/ folder

```ruby
index.json.rabl
```
And your done! Now that's what I call EASY. 

Note. index.json.rabl is where you put all of this stuff.

```ruby
collection @tours
```