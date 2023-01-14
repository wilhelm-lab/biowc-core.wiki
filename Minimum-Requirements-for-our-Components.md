Here's a rough idea of what your component should be able to do before you merge it into the `develop` branch:

* As many parameters as possible should be configurable when including the component into an HTML page without having to change the code. For every component these are properties like the **width** and **height** of the plot as well as potential **axis labels**. Beyond that, it depends on the kind of component. For example, if a plot includes lines, stuff that a user might want to configure are the width and height of each line as well as the [dasharray](https://www.w3docs.com/learn-css/stroke-dasharray.html). Here's an example of a component with configurable width and height:
```html
<my-component
 .width="500px"
 .height="42px"
></my-component>
```

* If applicable, each plot should have a **legend**
* The plot should be **downloadable** (see [here](https://github.com/wilhelm-lab/biowc-core/wiki/The-Download-Button))
* If applicable, add **tooltips**
* Each component must be [**unit-tested**](https://github.com/wilhelm-lab/biowc-core/wiki/Testing).
* Each component must include a **demo** in our repositories' [Storybook](https://github.com/wilhelm-lab/biowc-core/wiki/Storybook) (`stories` folder).