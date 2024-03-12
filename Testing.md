There are a number of testing tools for Javascript projects, including [Jest](https://jestjs.io/) and [Mocha](https://mochajs.org/). We use `@open-wc/testing`, since it is installed automatically when initializing an Open Web Components project.  
The syntax for writing tests is easy. For example, to test that a function `sum` can correctly sum up two numbers, you would write something like this: 
```
it('can add two numbers together', function () {
  expect(sum(39,3)).to.equal(42);
});
```

Examples/tutorials:
- Official tutorial: https://open-wc.org/docs/testing/testing-package/.
- https://luixaviles.com/2020/12/testing-web-components-karma-mocha-chai-typescript/ (GitHub: https://github.com/luixaviles/litelement-website)
- BioWC Scatter Plot component: `packages/biowc-scatter/test/biowc-scatter.test.ts`.
- BioWC Pathway component: https://github.com/kusterlab/biowc-pathwaygraph/blob/main/test/biowc-pathwaygraph.test.ts

In addition to the `@open-wc/testing` package, we use [Playwright](https://playwright.dev/) to run your tests in different browsers. Actually, you could also use Playwright to write full-fledged end-to-end tests, so we are not using all of its features here.  

Same as for demoing, please use [Fixtures](https://github.com/wilhelm-lab/biowc-core/wiki/Fixtures) to feed your tests with data.  

We have set up [husky](https://typicode.github.io/husky/#/) to run all tests whenever you want to commit code. husky also runs [ESLint](https://eslint.org/) and [Prettier](https://prettier.io/) to clean up and format your code in a consistent manner.