
## CSS Structure for Controller Layout

### General Structure
- The controller layout uses various `div` elements to represent different buttons, sticks, triggers, and bumpers on various types of game controllers.
- The CSS styling relies heavily on positioning, absolute placement, background images, and opacity to visualize the different components.
- Each component of the controller (buttons, sticks, triggers, etc.) is styled with classes that are reused for different types of controllers (Xbox, PS, DS4, etc.).
- The background images for these components (e.g., buttons, bumpers, triggers) will be set dynamically, depending on the controller and its state.

### Controller Container (`controller`)
```css
/* General controller layout */
.controller.<identifier> {
    background: url(your image url here); /* Background image of the controller */
    height: 123px; /* Fixed height for controller */
    width: 123px; /* Fixed width for controller */
    background-repeat: no-repeat; /* Ensures background image doesn't repeat */
}
```
This class serves as the main container for each controller type, ensuring a fixed size and preventing the background image from repeating.


The different identifiers for the controllers are

```css
/*XBOX 360*/
.controller.xbox-old {
  background: url('images/xbox-360-controller.png');
}

.controller.xbox {
  background: url('images/xbox-360-controller.png');
}

.controller.ps {
  background: url('images/ps4-controller.png');
}

.controller.ps4 {
  background: url('images/ps4-controller.png');
}

.controller.ps5 {
  background: url('images/ps4-controller.png');
}

.controller.custom {
  background: url('images/controller.png');
}
```
Ensure you change all the `.<identifier>` to the controller you are editing otherwise you wont see any changes!

The basic CSS is already provided in the GPV Code Editor, so all you need to do is update the image URLs, along with adjusting the dimensions and positioning as needed.

Whereever you see the below
```css
    left: 382px;
    top: 152px;
```

That is just where you want to change how far an element is from the left or from the top of the section!