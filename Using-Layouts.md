# Using Layouts in RABL

It may be desirable to use a common layout file for all JSON responses to include a response code or other metadata. For example, the [Google Geocoder API](http://code.google.com/apis/maps/documentation/geocoding/) returns a `status` field, and all response data under `results`.

When returning JSON data, the rails application will merge controller output with a layout file via `yield`, just as can be done with view layout files. Below is an example json layout file.

## Creating a JSON response layout using Erb


    # app/views/layouts/application.json.erb
    {
      "metadata": <%= @metadata.to_json.html_safe %>,
      "error": <%= @error.to_json.html_safe %>,
      "result": <%= yield %>
    }

## Creating a JSON response layout using Haml

    # app/views/layouts/application.json.haml
    :plain
      {
        "status": #{response.status},
        "error": #{@error.to_json.html_safe},
        "result": #{yield}
      }

## Creating a JSON response layout using Rabl

I use `Yajl` and `yajl-ruby` binding here, but what we really need — any json parser. So, choose any you like.

    # app/views/layouts/application.json.rabl
    node(:status) { response.status }
    node(:error)  { @error.to_json.html_safe }

    node(:result) do
      Yajl::Parser.parse(yield)
    end

In this case, the rendered output of your `.rabl` will appear under the `result` field (or wherever the **yield** is placed in the layout file).  The controller can pass metadata and error values via instance variables.

Note that `html_safe` prevents Rails from auto-escaping the JSON output. The `raw` helper can also be used. This [blog post](http://yehudakatz.com/2010/02/01/safebuffers-and-rails-3-0/) explains the difference.

### References
* Issue [#87](https://github.com/nesquena/rabl/issues/87)
* Issue [#99](https://github.com/nesquena/rabl/issues/99)
* Issue [#101](https://github.com/nesquena/rabl/issues/101)