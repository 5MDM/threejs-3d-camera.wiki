# Setting up the files
## The basic HTML file
First you need to make a basic HTML file:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Example File</title>
  </head>
  <body>
    
  </body>
</html>
```

After that, you'll need to add a canvas to the file and add an id to it:
```html
<body>
  <canvas id="c"></canvas>
</body>
```

Now you have a basic HTML file with a canvas to draw 3d graphics to

## The CSS styles
To know where your canvas is, you'll need to add some CSS styles. Let's start out by linking a 
CSS file in the `<head>` element of the HTML file from before:
```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

After that, create a file named "styles.css" at the same folder as your HTML file so that the 
HTML file can get the styles from it. If you want a different name for the file or a different 
location for it, make sure to put that path into the "href" attribute of the `<link>` element.  

To add a black background to the canvas, add this to the CSS file:
```css
#c {
  background-color: black;
}
```

When that's completed, refresh the page where you're viewing the HTML file. You should be able to see something like this:
![IMG_0856](https://github.com/5MDM/threejs-3d-camera/assets/110855261/75886569-43d4-4be8-a015-31a71bcc3318)

If you don't see a black rectangle, try to double check and see if there's any syntax errors or typos. If there are no errors, double check if the file is properly linked in the HTML file and check if the id of the canvas matches with the "#c" selector in the CSS file.  

Now edit the CSS file to this:
```css
html {
  height: 100%;
}

body {
  margin: 0;
  height: 100%;
}

#c {
  background-color: black;
  width: 100%;
  height: 100%;
}
```

Now the black rectangle, which is the canvas, should take up almost all of the area of the screen. It should look something like this:
![IMG_0857](https://github.com/5MDM/threejs-3d-camera/assets/110855261/27660581-dd1a-4d0f-8089-65c1e2249d32)

(If you're an advanced CSS person, you might be asking, why didn't I use "100vh" instead of setting both the body and html height to 100%? That's because using 100vh sometimes make things take up both the height of the browser view and the browser toolbar, especially in Safari, making it overflow through the top. This causes an unnecessary scrollbar to appear and the canvas starts to scroll)

# ControlCamera Guide
(This is still in development)

# MovementCamera Guide
(This is still in development)