Check out these resources:

 * http://stackoverflow.com/questions/9576756/using-rspec-how-do-i-test-the-json-format-of-my-controller-in-rails-3-0-11
 * https://github.com/nesquena/rabl/issues/130#issuecomment-5927085

In a nutshell be sure to use **render_views** to get tests passing:

```ruby
describe ApplicationsController do
  render_views

  let(:model) { Factory.create(:model) }

  subject { model }

  context "JSON" do

    describe "creating a new model" do
      context "when not authorized" do
        it "should not allow creation of an application" do
          json = { :format => 'json', :model => { :name => "foo", :description => "bar" } }

          post :create, json

          Application.count.should == 0
          response.status.should eq(403)
          JSON.parse(response.body)["status"].should == "error"
          JSON.parse(response.body)["message"].should =~ /authorized/
        end 
      end 
    end

  end
end
```

This advice might only pertain to Rails. In Sinatra or Padrino, my understanding is that this wouldn't be necessary.
