As of v0.1.4 the theme consists of only two parts that needed to be changed.
1. Background Color
2. Text Color

So, I've used CSS variables to achieve this.
In main.scss file [here](https://github.com/rohitjain00/dev-portfolio-blog/blob/7ab8a3cb7e879f4b90c5577d9401513565101aef/_sass/main.scss#L9) here the specified variables that would further change.

In the [theme.js](https://github.com/rohitjain00/dev-portfolio-blog/blob/master/assets/js/theme.js) all the themes are to be specified with background color and text color.

The [script.js](https://github.com/rohitjain00/dev-portfolio-blog/blob/master/assets/js/script.js) file contains all the logic that needs to be added.

[onLoad()](https://github.com/rohitjain00/dev-portfolio-blog/blob/7ab8a3cb7e879f4b90c5577d9401513565101aef/assets/js/script.js#L1) method iterates through the themeMap from `script.js` and adds `options` to the `[selector](https://github.com/rohitjain00/dev-portfolio-blog/blob/master/_includes/themeSelector.html)`.

The [toggleTheme()](https://github.com/rohitjain00/dev-portfolio-blog/blob/7ab8a3cb7e879f4b90c5577d9401513565101aef/assets/js/script.js#L13) method runs when the `selector's` value changes and the current theme and the element to apply on is provided to the `changeTheme()` method.

This changes the CSS variables and the themes are changes.



