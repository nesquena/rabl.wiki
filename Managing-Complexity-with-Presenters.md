When creating APIs, you should strive to manage complexity by using plain old ruby objects and presenters. RABL is a view and like all views, one of the [first principles of web development](http://fabrizioregini.info/blog/2012/04/14/design-advices-for-rails-rookies/) is to keep complex logic out of views. Keep complex logic in a [well-organized object that is well-testable](http://davidsommers.com/2012/07/27/testing-in-isolation-example-with-rabl.html).

## Quick Start

From David's [excellent post on presenters](http://davidsommers.com/2012/07/27/testing-in-isolation-example-with-rabl.html), we can see how to simplify complex RABL templates. Take this view as an example:

```ruby
# post_controller.rb
def show
  @post = Post.find(params[:id])
end

# show.rabl
object @post

attributes :title, :body

child :author do
  # root_object is a hack for accessing @post
  attribute :name => :author_name unless root_object.author == current_user
end

node :publication_date do |post|
  if post.status == 'published'
    post.published_date
  end
end
```

Simply organize the logic needed in the view within a presenter using [Draper](https://github.com/drapergem/draper) and/or plain ruby objects:

```ruby
# post_presenter.rb
class PostPresenter < Draper::Base
  decorates :post
  attr_reader :current_user

  def initialize(post, current_user)
    super(post)
    @current_user = current_user
  end

  def author_name
    author.name unless author == @current_user
  end

  def publication_date
    publication_date if status == 'published'
  end
end

# post_controller.rb
def show
  @post = PostPresenter.new(Post.find(params[:id]), current_user)
end

# show.rabl
object @post

attributes :title, :body, :author_name, :publication_date
```

Notice that now the logic and complexity is stored in a presenter object and the RABL template is kept clean of complex logic. Keeping complex logic out of views is an important principle in creating maintainable and well-tested applications.

## Resources

* [Presentation](https://github.com/nesquena/rabl/issues/221#issuecomment-5402411) and [another](https://github.com/nesquena/rabl/issues/229#issuecomment-5318382)
* [Delegation](https://github.com/nesquena/rabl/issues/274#issuecomment-6581758)
* [Decorator example](https://github.com/nesquena/rabl/issues/286#issuecomment-7027666)
* [Cache all output](https://github.com/nesquena/rabl/issues/281#issuecomment-6780104) and [more](https://github.com/nesquena/rabl/issues/221#issuecomment-5482412)

Great articles to read:
* [Decorators compared to Strategies, Composites, and Presenters](http://robots.thoughtbot.com/post/20964851591/decorators-compared-to-strategies-composites-and)
* [Better Ruby Presenters](http://blog.steveklabnik.com/posts/2011-09-09-better-ruby-presenters)

I cover most of the above with [Testing in isolation, example in RABL](http://davidsommers.com/2012/07/27/testing-in-isolation-example-with-rabl.html) on my blog. After writing that, I recently read [Objects on Rails](http://objectsonrails.com/) and found that Avdi Grimm covers much of the same but explains it better in book format.