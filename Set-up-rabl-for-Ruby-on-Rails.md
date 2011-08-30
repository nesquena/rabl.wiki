Setting up rabl on ruby on rails is easy. Infact it's as easy as 1..2..3

###Step 1. 

Add **RABL** to your `Gemfile`:

```ruby
gem 'rabl'
```

###Step 2. 

Set up you controller to respond to json. You can do this with `respond_to` or `render`, whatever you fancy. 

```ruby
class Api::ToursController < ApplicationController
  respond_to :json
  def index 
    @tours = Tour.all
  end
end
```

###Step 3. 

Now just add a template of type `.rabl` to match your controller action. For instance in this case the name of the template in the `view/api/tours` folder.

```ruby
index.json.rabl
```
And your done! Now that's what I call EASY. 

**Note:** `index.json.rabl` is where you pull all of this stuff.

```ruby
collection @tours
```