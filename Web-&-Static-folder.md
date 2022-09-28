# Web folder

This folder is used for `.lua` and `.html` files that should be visible on your site.
Creating any `.lua` or `.html` file here is the same as creating a new path. Those. if you create a `page.lua` file here, you will have already noticed in the browser that it most often refers to the paths `localhost:8080/page.lua`. So if you create a `page.html` file.

# Static folfer

This folder is used for uploading media files. That is, here you can put all the files that the user must upload. For example favicon.ico for the website logo. Here you can put any picture, song, css file and more.

Lua files should not be placed here, because they simply will not be executed, but immediately sent to the user.

# Important!

The static and web paths must not match.
For example, if you create `index.html` in static and in the web folder, the client will have the option from static.