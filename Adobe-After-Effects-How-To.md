### How to export an animation as a JSON file?
* follow this procedure https://github.com/airbnb/lottie-web to install bodymovin plugin. This plugin allows you to export animations from AE in a JSON format
* when you've finished animating, go **Window-->Extensions-->Bodymovin**; this opens the bodymovin extension tab
* first, select the target folder where you want to export the animation, then select one (or more) of the displayed compositions and click "**Render**". This writes the animation as JSON to the target directory/folder.

### How to display the exported JSON file in a live server?
* Install **Visual Studio Code**: https://code.visualstudio.com/
* Add **Live Server** extension to VSCode: https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer

* To open the JSON file inside VSCode: open CMD and navigate to the directory where the JSON file is saved (mine is _F:\Graphics\AdobeAE\anim\firstanimation_). First execute command `F:` to move to F disc and then `cd \Graphics\AdobeAE\anim\firstanimation` to move to that directory. Now execude command `code .` (no, not a mistake, dot must follow "code") --> VSCode will be opened with the JSON file in it. The name of my JSON animation file is _firstanim.json_

* Add three files which will be used to display the animation: _index.html_, _index.js_ and _main.css_. While inside index.html, just type `!` and then press `Enter`, most of the "skeleton" of the code will be autocompleted. After doing so, the index.html file looks like:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```
* Then, just add a **link** node to the **head** node with **rel** and **href** attributes. Make the **href** attribute point to _main.css_ file. Furthermore, add a one **div** and two **script** elements inside the **<body>** node. Make one of the scripts point to `https://cdnjs.cloudflare.com/ajax/libs/bodymovin/4.13.0/bodymovin.min.js` and the other to _index.js_ file. The first link has been found [here](https://cdnjs.com/libraries/bodymovin). Refer to [this](https://github.com/airbnb/lottie-web/wiki) page for more information about it's use. The completed index.html file look like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <link rel="stylesheet" href="main.css">
</head>
<body>

    <div id="bodymovin"></div>

    <!--from https://cdnjs.com/libraries/bodymovin -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/bodymovin/4.13.0/bodymovin.min.js"></script>
    <script src="index.js"></script>
    
</body>
</html>
```

* The _index.js_ file loads and renders the animation by using **bodymovin.loadAnimation** method. This is it's structure:
```javascript
var animation = bodymovin.loadAnimation({
    container: document.getElementById('bodymovin'), //must match with how you named div in index.html
    renderer: 'svg',
    loop: true,
    autoplay: true,
    path: 'firstanim.json' //must match with the name of the animation json file
    //for more options look at github
  })
```

* _main.css_ file defines the style of the html page and the style of corresponding components:

```css
body, html {
    height: 100%;
    margin: 0;
}

body {
    display: grid;
    justify-items: center;
}

#bodymovin {
    width: 250px;
}
```

* now, all that's left to do is save all of the files, right clicking on the .html file and selecting **Open With Live Server**. If this function has already been used a short time before the current launch, make sure to clear the needed port at the bottom-right of VSCode.

### How to export an animation from AE as Android AnimatedVectorDrawable xml file
* process is same as for the JSON file, just before clicking "Render" make sure to click the options wheel for the desired composition you are exporting and select **AVD**. Then click "Render".

### How to render a composition with transparent background?
Tutorial [here](https://www.premiumbeat.com/blog/quick-tip-exporting-with-alpha-channels-in-after-effects/).

* create a composition with the background colour to your liking. Add some text (just for testing purposes) and animate it's position to slide from the top to the centre of the composition.
* to make background transparent in editor, click the "Toggle Transparency Grid" button next to where cameras can be selected
* then, to export your animation to a video format and keep transparency, go to **Composition -> Add To Render Queue** and click on "_Lossless_" near where it says "_output module_" to open **Output Module Settings**. There, change the **Channels** in section **Video Output** to **RGB + Alpha**. Click Ok. Then, click the **Render** button.

Your animation is now transparent. To test that, open a new composition with a green background. Then, import the video of your animation  (browse wherever you've stored it on your computer) and add it to your composition, by dragging it from project resources panel to the composition panel below. When playing the animation in editor by hitting spacebar, you should now see white text animate from the top of the composition to its centre. Transparency has been achieved.

### How to import shapes from Adobe Illustrator to Adobe After Effects?
Watch this tutorial: https://www.youtube.com/watch?v=E3pHatQbZqk

If the resulting shape is pixelated, make sure you have the canvas and layers set to highest quality (set dropdown to the left of where it says Active Camera to full). Furthermore, it may be pixelated due to zoom. Set the zoom (first dropdown from the left in the same line where Active Camera is to 100%.

### Show only the kayframes in a specified layer inside the animation timeline
* select all of the layers
* press U on the keyboard

This shows only the data which is keyframed, making it much more easy to navigate.

### How to change the position of the object anchor point?
The **anchor point** of an object is the point relative to which transformations on that object are performed.
* press Y on the keyboard
* move the anchor point

### Scale entire composition
* select the composition you want to scale
* go **File --> Scripts --> Scale composition**
* specify new dimensions/scale factor

### Edit duration of the animation
* go to **Composition** --> **Composition settings** and then change the duration.

