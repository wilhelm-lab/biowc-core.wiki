# Template section

- Copy all HTML code of template into `render()`

### Vue.js
```html
<template>
  <div id="scatterplot" />
</template>
```

### Web components
```js
render() {
  return html` <div id="scatterplot"></div> `;
}
```

# Script section

## Imports

- Replace `require` by `import`

### Vue.js
```js
const d3 = require('d3')
```

### Web components
```js
import * as d3 from "d3";
```

## Props

- Copy props into `static get properties()`
- Move default values to the `constructor()` function.

### Vue.js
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

### Web components
```js
  static get properties() {
    return {
      identifier1: {
        type: String,
      },
      identifier2: {
        type: String,
      },
      expressions1: {
        type: Array,
      },
      expressions2: {
        type: Array,
      },
    };
  }

  constructor() {
    super();
    this.identifier1 = '';
    this.identifier2 = '';
    this.expressions1 = [];
    this.expressions2 = [];
  }
```

## Data (NOT TESTED)

- Make data fields non-attribute properties

### Vue.js
```js
  data: () => ({
    expressionsCommon: []
  }),
```

### Web components
```js
  static get properties() {
    return {
      expressionsCommon: {
        type: Array,
        attribute: false,
      },
    };
  }

  constructor() {
    super();
    this.expressionsCommon = [];
  }
```

## Methods

- Copy methods below the `render` method
- Remove commas between methods
- If present, remove the `function()` part in function definitions, e.g. `getExpressionInCommonSamples: function ()` becomes `getExpressionInCommonSamples()`

### Vue.js
```js
  methods: {
    updateScatterPlot () {
      ...
    },
    getExpressionInCommonSamples: function () {
      ...
    },
```

### Web components
```js
  updateScatterPlot() {
    ...
  }

  getExpressionInCommonSamples() {
    ...
  }
```

## Emit calls (NOT TESTED)

- Replace `emit` by `CustomEvent` and `dispatchEvent`

### Vue.js
```js
  onScatterSelect: function () {
    this.$emit("biowc-scatter-select", this.selectedPoints);
  },
```

### Web components
```js
  private onScatterSelect() {
    const selectEvent: ScatterSelectEvent = new CustomEvent(
      'biowc-scatter-select',
      {
        detail: {
          selectedPoints: this.selectedPoints,
        },
      }
    );

    this.dispatchEvent(selectEvent);
  }
```

## Watch (NOT TESTED)

- Replace `watch` with `updated()` method

### Vue.js
```js
  watch: {
    expressions1: function () {
      this.updateScatterPlot()
    },
    expressions2: function () {
      this.updateScatterPlot()
    }
  },
```

### Web components
```js
  updated(changedProperties) {
    if (changedProperties && (changedProperties.has("expressions1") || changedProperties.has("expressions2"))) {
      this.updateScatterPlot();
    }
  }
```

## Replacing d3.select

- Replace `d3.select()` by going through `this.shadowRoot` first

### Vue.js
```js
  d3.select('#scatterplot')
```

### Web components
```js
  d3.select(this.shadowRoot).select('#scatterplot')
```

# Styles section

- Copy css into `static get styles()`

### Vue.js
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

### Web components
```js
  static get styles() {
    return css`
      .tooltip {
        position: absolute;
        font-size: 12px;
        width: auto;
        height: auto;
        pointer-events: none;
        background-color: white;
      }
    `;
  }
```

# Creating a demo page

- Add initialization and passing of properties in `demo/index.html`, e.g.:
  ```js
  const idKey = 'Sample name';
  const valueKey = 'abundance';
  const xLabel = 'abundance Gene_X'
  const xValues = [{'Sample name': 'sample1', 'abundance': 1}, 
                    {'Sample name': 'sample2', 'abundance': 3}, 
                    {'Sample name': 'sample3', 'abundance': 3}];
  const yLabel = 'abundance Gene_Y'
  const yValues = [{'Sample name': 'sample1', 'abundance': 1}, 
                    {'Sample name': 'sample2', 'abundance': 2}, 
                    {'Sample name': 'sample3', 'abundance': 3}];
  render(
    html`
      <biowc-scatter
          .idKey=${idKey}
          .valueKey=${valueKey}
          .xLabel=${xLabel}
          .yLabel=${yLabel}
          .xValues=${xValues}
          .yValues=${yValues}>
        some light-dom
      </biowc-scatter>
    `,
    document.querySelector('#demo')
  );
  ```