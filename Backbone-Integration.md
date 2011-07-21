More of a placeholder, but would love a guide detailing backbone integration. For now:

> To answer my own question somewhat, this works:
>
> 1) Create a partial for the object, this has to be named "app/views/model/_foo.json.rabl", note the leading > underscore to indicate a partial.
> 2) In your HTML view: render('model/foo.json.rabl', object: foo_object)
>
> This is not as clean as it could be, but this is 99% of the way there and it works.

https://github.com/nesquena/rabl/issues/42#issuecomment-1626084