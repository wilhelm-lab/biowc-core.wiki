In general: Take the scatter plot as an example. The old Vue.js version is in `deprecated-vue-components/src/components/ScatterPlot.vue`, the new Web Component version is in `packages/biowc-scatter/src`.  

The following are some general rules how to translate from Vue to Web Components. This doesn't mean you have to create every Web Component as an exact reproduction of a Vue component - feel free to start from scratch or using other templates.  
A Vue file always consists of three sections: Template (HTML), Script (JS), and Style (CSS).

# Template section

- Copy all HTML code of template into `render()`

**Vue.js**
```html
<template>
  <div id="scatterplot" />
</template>
```

**Web components**
```js
render(): HTMLTemplateResult {
  return html` <div id="scatterplot"></div> `;
}
```

# Script section

## Imports

- Replace `require` by `import`

**Vue.js**
```js
const d3 = require('d3')
```

**Web components**
```js
import * as d3 from "d3";
```

## Props

- Convert `Vue` props into `lit` properties:

**Vue.js**
```js
  props: {
    identifier1: {
      type: String,
      default: ''
    },
    identifier2: {
      type: String,
      default: ''
    },
    expressions1: {
      type: Array,
      default: () => []
    },
    expressions2: {
      type: Array,
      default: () => []
    }
  },
```

**Web components**
```js

  @property({ attribute: false })
  identifier1: string = '';

  @property({ attribute: false })
  identifier2: string = '';

  @property({ attribute: false })
  expressions1: { 'Sample name': string; 'Z-score': number}[] = [];

  @property({ attribute: false })
  expressions2: { 'Sample name': string; 'Z-score': number}[] = [];

```

## Data

- Data fields become either properties or just class members (usually class members should be fine, you shouldn't access data from the outside)

**Vue.js**
```js
  data: () => ({
    expressionsCommon: [],
    myInternalDatum: ''
  }),
```

**Web components**
```js
  @property({ attribute: false })
  expressionsCommon: { id: string; xValue: number; yValue: number }[] = [];

  myInternalDatum: string = '';
```

## Methods

- Copy methods below the `render` method
- Remove commas between methods
- If present, remove the `function()` part in function definitions, e.g. `getExpressionInCommonSamples: function ()` becomes `getExpressionInCommonSamples()`
- Consider making methods `private` or `static`. In most cases methods can be `private`. If they don't use object attributes (aka `this` does not appear in the method body), they should be `static`. A static method needs to be invoked via the class name instead of `this`.   
In the example below, assume we are inside a class called `BiowcMyComponent`:

**Vue.js**
```js
  methods: {
    updateScatterPlot () {
      ...
    },
    getExpressionInCommonSamples: function () {
      ...
      this.updateScatterPlot()
      ...
    },
```

**Web components**
```js
  private static _updateScatterPlot() {
    ...

  }

  private getExpressionInCommonSamples() {
    ...
    BiowcMyComponent._updateScatterPlot()
    ...
  }
```

## Emit calls

- Replace `emit` by `CustomEvent` and `dispatchEvent`
- Put any payload into the `detail` key of the `eventInitDict`
- Consider setting flags such as `bubbles` or `cancelable` (see here: https://developer.mozilla.org/en-US/docs/Web/API/Event)

**Vue.js**
```js
  onScatterSelect: function () {
    this.$emit("biowc-scatter-select", this.selectedPoints);
  },
```

**Web components**
```js
  private _onScatterSelect() {
    const selectEvent: ScatterSelectEvent = new CustomEvent(
      'biowc-scatter-select',
      {
        bubbles: true,
        detail: {
          selectedPoints: this.selectedPoints,
        },
      }
    );

    this.dispatchEvent(selectEvent);
  }
```

## Watch
`watch` is a Vue feature that runs code whenever a property changes its value.
- Replace `watch` with a `lit` lifecycle method, e.g. `updated()` or `firstUpdated()` (need to decide individually which one applies).
See here for an overview of `lit` lifecycle methods: https://lit.dev/docs/v1/components/lifecycle/

**Vue.js**
```js
  watch: {
    //This function is invoked when expressions1 changes
    expressions1: function () {
      this.updateScatterPlot()
    },
    expressions2: function () {
      this.updateScatterPlot()
    }
  },
```

**Web components**
```js
  protected updated(_changedProperties: PropertyValues) {
      ...
      //Do smth. like this (haven't tested)
      if('expressions1' in _changedProperties){
          this.updateScatterPlot()
      } 
      ...
      //All lifecycle methods need to call the super method, make sure you don't forget that!
      //If you are using an IDE, it will remind you of this ;-)
      super.updated(_changedProperties);
    }
  }
```

## Replacing d3.select

- Replace `d3.select()` by going through `this.shadowRoot` first
- We have the convention in our BioWC to set up a method `_getMainDiv` that does this


**Vue.js**
```js
  d3.select('#scatterplot')
```

**Web components**
```js

    private _getMainDiv() {
      // Typescript throws an error because this.shadowRoot does not have the expected type.
      // We didn't find a way to bypass this yet, 
      // so for now you need to suppress the error with the following line:
      // @ts-ignore
      return d3.select(this.shadowRoot).select<SVGElement>('#scatterplot');
  }

```



# Styles section

- Copy css into a separate styles file and import them into the Web component

**Vue.js**
```html
<style>
.tooltip {
  position: absolute;
  font-size: 12px;
  width: auto;
  height: auto;
  pointer-events: none;
  background-color: white;
}
</style>
```

**Web components**  
*biowc-scatter.css.ts*
```js
import { css } from 'lit';

export default css`
  .tooltip {
    position: absolute;
    font-size: 12px;
    width: auto;
    height: auto;
    pointer-events: none;
    background-color: white;
  }
`;
```

*BiowcScatter.ts*
```js
import styles from './biowc-scatter.css';

...
export class BiowcScatter extends LitElement {
  static styles = styles;

...
```



