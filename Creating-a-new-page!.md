# Create About page
`About` is a general page, not used for creating anything specific - just show information. Much like the landing page.

For this, we use the `Presentation`-controller.

Start the application with `docker-compose up` first!

## Create a route
- We want a route like `synka.app/about`
- Try running `docker-compose exec web rails routes`
- A list will be printed, in the end we find the row:
` root GET    /                                                        presentation#index`

  - `root` is the specific name of this route, and in a view we can use the method `root_path` to get this url.
  - `GET` is a HTTP-verb, which is used when a user wants to get information, we display a page.
  - `/` is the path, our root path `synka.app/`
  - `presentation#index` is representing which Controller is responsible for this page, `controller#action`. Meaning this route will call the `PresentationController.index`-method, found in [app/controllers/presentation_controller.rb](https://github.com/davidwessman/sync-hours/blob/master/app/controllers/presentation_controller.rb#L4).

- In the end of the `config/routes.rb` file, just above the `root`-path, we add our new route: `get(:about, controller: :presentation, action: :about)`
- Rerun `docker-compose exec web rails routes` and notice the output of our new route!
- Visit the page `synka.app/about`.

## Creating a controller action
- When we visit `synka.app/about`, we get an error: `The action 'about' could not be found for PresentationController`.
- Add a new method in the PresentationController:
```
def about
  @message = "Hello visitor!"
end
```
- Try to visit the page again!

## Creating the view
- Each page we view has its own html-file as well, for `root` we are using `presentation#index`. This file is located in `app/views/presentation/index.html.erb`. We need to create a new file for our new route.
- Add `about.html.erb` to the folder and write something in it!
- Visit the page again, voila!