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
  - `presentation#index` is representing which Controller is responsible for this page, `controller#method`. Meaning this route will call the `PresentationController.index`-method, found [here](https://github.com/davidwessman/sync-hours/blob/master/app/controllers/presentation_controller.rb#L4).