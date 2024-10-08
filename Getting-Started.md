# Welcome to the GamepadVision wiki!
In this wiki, there will be some basic documentation on how to get started with using the site.

----

## The steps

- Firstly you need to [visit the actual site](https://gamepadvision.netlify.app/)
- Press `Continue` 
<br><br>
![gamepadvision netlify app_](https://github.com/user-attachments/assets/08309c04-20e9-42b0-97ae-08ae1ad55618)
- Once redirected, you will see a `red` banner on the top
<img src="https://github.com/user-attachments/assets/8ea554a8-800e-4fd2-9e53-08c314ae6fe9" width="500">
<br>

- If you have a controller simply press a button, if you don't, click the red banner.

## Using GPV without a controller
Here, everything is the same as if you had a controller and wanted to use the site, the only difference is you use the mouse to "press" the buttons on the displayed controller. (You select the controller manually on the left dropdown)

## Using the site

- When you press a button on the controller, it will automatically:
  - Select the controller (if it is known), otherwise, again select the controller manually.
  - If you just want to use the basic controllers, simply press "update URL" and paste the URL in your browser.
<br><br>
![gamepadvision netlify app_gpvision](https://github.com/user-attachments/assets/ea9678ca-960f-472b-93a6-33196a459596)

## Writing different controller CSS
- If you are making CSS for a custom `XBOX 360` controller, you will use these two classes: `.controller.xbox-old`
- If you are making CSS for a custom `XBOX ONE` controller, you will use these two classes: `.controller.xbox`
- If you are making CSS for a custom `PS3` controller, you will use these two classes: `.controller.ps`
- If you are making CSS for a custom `PS4` controller, you will use these two classes: `.controller.ds4`
- If you are making CSS for a custom `PS5` controller, you will use these two classes: `.controller.ds5`
- If you are making CSS for a custom `controller that is not on the site by default`, you will use these two classes: `.controller.custom`

**NOTE**: You can use the `custom` class for controllers that are on the site by default. (A lot easier in the long run if you will make multiple controllers)

### CSS
Below is super basic `CSS` for a `custom` controller, which if you use, you will need to modify to work with your assets! We will be adding a more in-depth `docs` for the `CSS`.
```css
/* Begin Custom Controller Styling */

.controller.custom {
    background: url(custom-assets/custom-controller.png) no-repeat center center;
    background-size: cover;
    height: 700px;
    width: 1200px;
    position: relative;
}

/* Triggers */
.controller.custom .triggers {
    width: 598px;
    height: 90px;
    position: absolute;
    left: 299px;
    top: 38px;
}

.controller.custom .trigger {
    width: 99px;
    height: 100%;
    background: url(custom-assets/Trigger_Pressed.png);
    opacity: 0;
}

.controller.custom .trigger.left {
    float: left;
}

.controller.custom .trigger.right {
    float: right;
    background-position-x: 99px;
}

.controller.custom .trigger-button {
    position: absolute;
    width: 50px;
    height: 50px;
    background: url(custom-assets/TriggerButton.png) no-repeat center center;
    opacity: 0;
}

.controller.custom .trigger-button.left {
    left: 0;
}

.controller.custom .trigger-button.right {
    right: 0;
}

/* Bumpers */
.controller.custom .bumpers {
    position: absolute;
    width: 672px;
    height: 23px;
    left: 263px;
    top: 132px;
}

.controller.custom .bumper {
    width: 200px;
    height: 45px;
    background: url(custom-assets/Bumper.png) no-repeat;
    opacity: 0;
}

.controller.custom .bumper.left {
    float: left;
}

.controller.custom .bumper.right {
    float: right;
    transform: rotateY(180deg);
}

.controller.custom .bumper.pressed {
    opacity: 0.8;
}

/* Touchpad */
.controller.custom .touchpad {
    width: 350px;
    height: 300px;
    position: absolute;
    left: 425px;
    top: 74px;
}

.controller.custom .touchpad.pressed {
    background: url(custom-assets/Touchpad.png) no-repeat center;
}

/* Meta button */
.controller.custom .meta {
    width: 100px;
    height: 100px;
    position: absolute;
    left: 546px;
    bottom: 264px;
}

.controller.custom .meta.pressed {
    background: url(custom-assets/Home.png) no-repeat center;
}

/* Arrows */
.controller.custom .arrows {
    position: absolute;
    width: 352px;
    height: 46px;
    top: 142px;
    left: 227px;
}

.controller.custom .back,
.controller.custom .start {
    width: 26px;
    height: 43px;
    background: url(custom-assets/Select.png);
    opacity: 0;
}

.controller.custom .start {
    position: absolute;
    left: 546px;
    bottom: -30px;
}

.controller.custom .back {
    position: absolute;
    left: 170px;
    bottom: -30px;
}

.controller.custom .back.pressed,
.controller.custom .start.pressed {
    opacity: 1;
}

/* ABXY Buttons */
.controller.custom .abxy {
    position: absolute;
    width: 170px;
    height: 171px;
    top: 200px;
    left: 762px;
}

.controller.custom .button {
    position: absolute;
    width: 55px;
    height: 55px;
    background: url(custom-assets/FaceButtons.png);
}

.controller.custom .button.pressed {
    background-position-y: 55px;
}

.controller.custom .a {
    background-position: 0 0;
    bottom: 0px;
    left: 58px;
}

.controller.custom .b {
    background-position: -57px 0;
    top: 57px;
    right: -3px;
}

.controller.custom .x {
    background-position: -113px 0;
    top: 57px;
}

.controller.custom .y {
    background-position: 55px 0;
    left: 58px;
    bottom: 119px;
}

/* Sticks */
.controller.custom .sticks {
    position: absolute;
    width: 364px;
    height: 105px;
    top: 348px;
    left: 422px;
}

.controller.custom .stick {
    position: absolute;
    background: url(custom-assets/Sticks.png);
    height: 94px;
    width: 94px;
}

.controller.custom .stick.pressed.left {
    background-position-x: -96px;
}

.controller.custom .stick.pressed.right {
    background-position-x: -192px;
}

.controller.custom .stick.left {
    top: 0;
    left: 0;
}

.controller.custom .stick.right {
    top: calc(100% - 105px);
    left: calc(100% - 105px);
}

/* DPad */
.controller.custom .dpad {
    position: absolute;
    width: 125px;
    height: 126px;
    top: 220px;
    left: 286px;
}

.controller.custom .face {
    background: url(custom-assets/Dpad.png);
    position: absolute;
}

.controller.custom .face.up,
.controller.custom .face.down {
    width: 37px;
    height: 52px;
}

.controller.custom .face.left,
.controller.custom .face.right {
    width: 52px;
    height: 40px;
}

.controller.custom .face.up {
    left: 44px;
    top: 0;
    background-position: -37px 0px;
}

.controller.custom .face.down {
    left: 44px;
    bottom: 0;
    background-position: 0px 0;
}

.controller.custom .face.left {
    top: 45px;
    left: 0;
    background-position: 104px 0;
}

.controller.custom .face.right {
    top: 45px;
    right: 0px;
    background-position: 52px 0;
}

.controller.custom .face.pressed {
    background-position-y: 52px;
}

/* End Custom Controller Styling */
