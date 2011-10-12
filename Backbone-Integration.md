More of a placeholder, but would love a guide detailing backbone integration. For now:

> To answer my own question somewhat, this works:
>
> 1) Create a partial for the object, this has to be named `app/views/foo/_bar.json.rabl`.
> Note the leading underscore to indicate a partial.
>
> 2) In your HTML view: `render('foo/bar.json.rabl', object: foo_object)`
> where it is assumed the rabl template makes use of a `@object` variable.
>
> This is not as clean as it could be, but this is 99% of the way there and it works.

ref: https://github.com/nesquena/rabl/issues/42#issuecomment-1626084