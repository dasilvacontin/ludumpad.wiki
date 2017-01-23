### Goals as a Product (user-wise)

### Goals as a Library (dev-wise)

- easy to get started with the defaults
- easy to specify the required inputs
- easy to create new Input Components
- 

### Personas (game examples)

- Pottersmash. Controller UI requires:
  - tutorial/instructions page swiper
  - option selector with images (for selecting Hogwarts school)
  - analog + swipe area
  - triple button smasher (button with text + image + color)

Ideal implementation (?):

```html
<scene id="tutorial">
  <swiper>
    <items>
      <item>
        <img src="images/tutorial-01.png">
        <p>Lorem ipsum dolor sit amet...</p>
      </item>

      <item>
        <img src="images/tutorial-02.png">
        <p>Lorem ipsum dolor sit amet...</p>
      </item>

      <item>
        <img src="images/tutorial-03.png">
        <p>Lorem ipsum dolor sit amet...</p>
      </item>
    </items>

    <button goto="pick-house">Play!</button>
  </swiper>
</scene>

<scene id="pick-house">
  <full-screen-picker>
    <h1>Choose your House!</h1>

    <option><img src="images/griffindor-shield.png"></option>
    <option><img src="images/hufflepuff-shield.png"></option>
    <option><img src="images/ravenclaw-shield.png"></option>
    <option><img src="images/slytherin-shield.png"></option>

    <button goto="waiting">Done</button>
  </full-screen-picker>
</scene>
```