## Meeting Notes

- Issue [#70](https://github.com/ElixirSeattle/xebow/issues/70): Refactor config value casting
  - Jesse is hacking away at this.
- Select boxes
  - We don't have control of the styling of the options list.
  - To style the options list we would need to hide the default list, construct a new one in HTML, and handle the actions with Javascript.
  - [Tailwind](https://tailwindui.com/components/application-ui/forms/select-menus) has a note in their select menu source code that they're planning to build low-level libraries to make this easier.
- CI
  - We're checking tests, dialyzer, credo, formatting.
  - GitHub Actions is close to releasing [composite steps](https://docs.github.com/en/actions/creating-actions/creating-a-composite-run-steps-action).
  - [AFK's CI](https://github.com/doughsay/afk/blob/629ee4b270a6422e9485060c4abe381d98c8acd6/.github/workflows/ci.yml) is being prepped for this refactor.
  - What are we doing for CSS/Javascript around CI?
    - Enforcing style: [ESLint](https://eslint.org/), [prettier](https://prettier.io/)
    - Not sure what to use for CSS
    - Prettier will take a lot of configuration because out of the box it doesn't follow the Phoenix Javascript style.
    - How are we testing that the UI does what it's supposed to do?
      - [Cypress](https://www.cypress.io/) - Browser automation, similar to [Selenium](https://www.selenium.dev/).
      - This might not be worth the effort yet.
      - The LiveView tests are a perfect place to start for now.