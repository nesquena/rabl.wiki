When creating APIs, you should strive manage complexity by using plain old ruby objects and presenters. RABL is a view and like all views, one of the [first principles of web development](http://fabrizioregini.info/blog/2012/04/14/design-advices-for-rails-rookies/) is to keep complex logic out of views. Keep complex logic in a [well-organized object that is well-testable](http://davidsommers.com/2012/07/27/testing-in-isolation-example-with-rabl.html).

## Resources

* [Presentation](https://github.com/nesquena/rabl/issues/221#issuecomment-5402411) and [another](https://github.com/nesquena/rabl/issues/229#issuecomment-5318382)
* [Delegation](https://github.com/nesquena/rabl/issues/274#issuecomment-6581758)
* [Decorator example](https://github.com/nesquena/rabl/issues/286#issuecomment-7027666)
* [Cache all output](https://github.com/nesquena/rabl/issues/281#issuecomment-6780104) and [more](https://github.com/nesquena/rabl/issues/221#issuecomment-5482412)

Great articles to read:
* [Decorators compared to Strategies, Composites, and Presenters](http://robots.thoughtbot.com/post/20964851591/decorators-compared-to-strategies-composites-and)
* [Better Ruby Presenters](http://blog.steveklabnik.com/posts/2011-09-09-better-ruby-presenters)

I cover most of the above with [Testing in isolation, example in RABL](http://davidsommers.com/2012/07/27/testing-in-isolation-example-with-rabl.html) on my blog. After writing that, I recently read [Objects on Rails](http://objectsonrails.com/) and found that Avdi Grimm covers much of the same but explains it better in book format.