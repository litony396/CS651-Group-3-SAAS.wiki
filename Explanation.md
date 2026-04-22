## index.html

This file is just a simple html file that gives a form that waits for an image to be uploaded. The most important parts of this are the initial form tag and the input tag of the form. The form tag is as follows:

```<form action="/upload" method="POST" enctype="multipart/form-data">```

The action tells this form to send its data to the /upload page on this server when the user submits the image. This page is built by our app.js. The method is a POST because we have to upload the image to the server. The enctype is set to multipart/form-data in order to let the user upload a file using the form.

The input tag is:

```<input type="file" name="image" accept="image/*" required>```

The type is used to render a button that starts the image upload. The name is used to connect this upload for use in app.js. The accept is used to specify that you must upload an image file. Finally, we make this a required form input in order to force the user to actually upload an image.