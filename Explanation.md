# Code

## index.html

This file is just a simple html file that gives a form that waits for an image to be uploaded. The most important parts of this are the initial form tag and the input tag of the form. The form tag is as follows:

```<form action="/upload" method="POST" enctype="multipart/form-data">```

The action tells this form to send its data to the /upload page on this server when the user submits the image. This page is built by our app.js. The method is a POST because we have to upload the image to the server. The enctype is set to multipart/form-data in order to let the user upload a file using the form.

The input tag is:

```<input type="file" name="image" accept="image/*" required>```

The type is used to render a button that starts the image upload. The name is used to connect this upload for use in app.js. The accept is used to specify that you must upload an image file. Finally, we make this a required form input in order to force the user to actually upload an image.

## app.js
This file starts by importing all the packages that we need. Those are express, multer in order to handle the image upload in memory, the Google Cloud Vision API libraries, and path.

```
const app = express();
const upload = multer({ storage: multer.memoryStorage() });
const client = new vision.ImageAnnotatorClient();
```
This code initializes some variables we will be using in this code. ```app``` is used to route with express. ```upload``` uses multer to store the uploaded image in memory rather than requiring the server to save the file locally. ```client``` lets us communicate with the Google Vision client. This does not require an API key since when this file is on App Engine, this will automatically use the credentials of the project it is uploaded to in order to authenticate.

```
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'index.html'));
});
```
Here, we are using express to serve index.html to whoever visits the site and sends a get request on the root directory.

Now we are actually going into the code that handles the image and then creation of the page with the labels.

```
app.post('/upload', upload.single('image'), async (req, res) => {
    if (!req.file) {
        return res.status(400).send('Must Upload Image File');
    }

```
This code listens for post requests at /upload, takes in the uploaded image with multer using upload.single('image') where 'image' is the name of the file input in index.html. Then, we check that the user has actually uploaded a file to let us error gracefully just in case.  

```
    try {
        // send uploaded image to the vision API
        const [result] = await client.labelDetection(req.file.buffer);
        const labels = result.labelAnnotations;

        // build HTML response
        let htmlResponse = `
            <!DOCTYPE html>
            <html>
            <head>
                <title>Cloud Vision Results</title>
            </head>
            <body>
                <h2>Detected Labels</h2>
                <ul>
        `;

        if (labels.length > 0) {
            labels.forEach(label => {
                htmlResponse += `<li>${label.description}</li>`;
            });
        } else {
            htmlResponse += `<li>No labels detected</li>`;
        }
        htmlResponse += `
                </ul>
                <br>
                <a href="/">Upload another image</a>
            </body>
            </html>
        `;

        // serve HTML to browser
        res.send(htmlResponse);

    } catch (error) {
        res.status(500).send('Error Processing Image');
    }
});
```
Then, we setup a try, catch block just in case we error. If we error we send a message back that an error has occurred. We then ask the Google Vision API to detect labels in our input image and then store it in ```result```. Then, we extract the names of the labels and put them in ```labels```. The rest of this code block is just building the html file which actually displays these labels. First we add all the headers and text denoting that these are the detected labels. Then, start an html list and we iterate through the labels and create a list entry for each label. Then, we build a link that takes you back to the root for index.html if the user wants to upload another image. Finally, this HTML response is sent to the user. 

```
const PORT = process.env.PORT || 8080;
app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```
This code block at the end is just to start the server. 

# Deployment

## package.json and app.yaml
We make the package.json so that GAE knows what versions our dependencies are as well as give a start script that runs app.js. Then the app.yaml is made so that GAE knows which version of nodejs to use as well as the service we are deploying onto. 

## Uploading to GAE
First, we make a new project for this app. Then, we search for "Cloud Vision API" and enable it for this project. Then, we run 'gcloud init' in our CLI, select the account, and then select the project that we just created. Now, in the directory of the source files, we run 'gcloud app deploy', select a region, and then upload the files. 
<img width="100%" alt="App Engine" src="https://github.com/user-attachments/assets/d187c986-5d24-42f3-9fe4-e679f99cd26d" />
