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
    - [#646](https://github.com/actions/runner/issues/646): Next Steps for Fully Functioning Composite Actions
  - [AFK's CI](https://github.com/doughsay/afk/blob/629ee4b270a6422e9485060c4abe381d98c8acd6/.github/workflows/ci.yml) is being prepped for this refactor.
  - What are we doing for CSS/Javascript around CI?
    - Enforcing style: [ESLint](https://eslint.org/), [prettier](https://prettier.io/)
    - Not sure what to use for CSS
    - Prettier will take a lot of configuration because out of the box it doesn't follow the Phoenix Javascript style.
    - How are we testing that the UI does what it's supposed to do?
      - [Cypress](https://www.cypress.io/) - Browser automation, similar to [Selenium](https://www.selenium.dev/).
      - This might not be worth the effort yet.
      - The LiveView tests are a perfect place to start for now.
- KiCad / PCB
  - Nobody has started working on KiCad yet.
  - Keyboard [PCB Designer Guide](https://wiki.ai03.com/books/pcb-design/chapter/pcb-designer-guide)
  - Matrix design
    - Put a diode in the matrix for every switch to prevent [ghosting](http://blog.komar.be/how-to-make-a-keyboard-the-matrix/).
      - There are also ways in software to prevent ghosting. QMK has it. But we should build it out the right way.
    - How does this relate to the TI [LM8330](https://www.ti.com/lit/ds/symlink/lm8330.pdf) keypad controller?
      - Can't find a diagram in the datasheet showing the diode in the matrix, but that doesn't mean it's not necessary.
      - We should design the matrix to include the diodes where it's supposed to.
      - We poll to get data out of the matrix IC.
      - The IC has a buffer that stores the key events.
      - The way we've been doing matrix scanning so far, we support pressing all of the keys at once; there is no key limit.
  - The Keybow is using Kailh hot swap sockets. (People have repurposed SIP sockets for keyboard keys, but they're not designed for that.)
  - It would be good to have hot-swap switches on the prototype board.
- Scan rate
  - Want more than a 1000Hz poll rate to be competitive with other keyboards (it's a marketing thing).
  - We could have more than one scan matrix for the keys if necessary.
  - Can't seem to find the scan time of the TI chip. Might have to get one and measure it.
- LEDs
  - 

## Resources

- [Magicforce 64 keyboard](https://www.amazon.com/Qisan-Mechanical-Keyboard-68-Keys-Magicforce/dp/B01E8KO2B0)
- [Kailh hot-swappable sockets](https://www.amazon.com/Hot-swappable-Socket-CPG151101S11-Mechanical-Keyboard/dp/B07K8CCMQZ) (50 pcs)