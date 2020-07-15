## Meeting Notes
### Architecture discussion
- [PR 77](https://github.com/ElixirSeattle/xebow/pull/77) - Diagram
- Remove `render_in` delay from `Animation.new`. We can't think of a use case for this.
  - The initial delay was intended to be the animation implementer's decision.
- Should we model playing animations as a stack?
  - Push/pop animations - When an animation is pushed, the underlying one is paused and the latest plays. (Like a modal)
  - The ability to play/stop animations is needed first; the stack could be added on in another iteration.
- `Engine.start_link` doesn't need to take an initial animation. Just play the first animation with a call to the play function.
- Issue: New paintables (displays) that register themselves start with black pixels.
  - Any time someone registers the engine can call the paint function as part of registration. [#80](https://github.com/ElixirSeattle/xebow/issues/80)
  - What happens if the engine doesn't have a last frame or if it crashes and comes back up?
    - It's not noticeable right now; if it is, it looks like a stutter.
    - QMK freezes on the last animation that was animating (what we do right now).
    - Do we want to reinitialize with black pixels?
      - As a user it's probably more desirable for the LEDs to freeze on the last frame than to have them go black.
- Animation config
  - How do you change the config in the running engine?
    - Keep the engine read config function; remove set config.
    - The application holds on to the config and calls the engine's set config function when the config is changed.
    - Maybe have config stored in a read-optimized ETS table, with a config module exposing functions for those operations.
      - Try to keep config an application concern to start with.
  - Currently, animation creates a config for you. It's a black box. Pulling out the config feels kind of wrong.
    - This goes along with how we might want to decompose `Animation`.
    - Add `Animation.get_config`?
    - Instantiating an animation takes a `%Config{}`?
    - Users should be able to set up presets for animations they like and store them somewhere.
    - Animation implementer exposes the initial config settings through keywords for `.new`?
    - Store the config as keyword lists? But how do we perform validation on that?
    - Does the keyboard layout/config affect an animation config?
      - Yes, the engine is taking the LED layout for `start_link`.
      - The layout of LEDs get passed into `Animation.new`.
      - If we pass an animation to engine rather than an animation type, we may not need to also pass LEDs to the engine because it can get them from the animation.
        - The opposite direction is that engine could pass the LED layout to the animation on each `render` call, but that wouldn't be efficient. Also, almost every animation is using the LED layout in `Animation.new`.
- Layout
  - Should it be in `config.exs`?
    - Does that limit interfacing with [keyboard-layout-editor](http://www.keyboard-layout-editor.com/) raw data in the future?
    - If we proceed with expanding the UI towards the [rgb_matrix_simulator](https://github.com/doughsay/rgb_matrix_simulator), we may want the ability to switch layouts in the UI at runtime.
  - Should layouts be in the animation library?
    - tl;dr We're deferring this convo.
    - Xebow `Layout` is meant to be a unified layout library that can support layouts of any components.
      - Unified description of a physical keyboard.


## Action items
- Remove `render_in` delay from `Animation.new`. [#66](https://github.com/ElixirSeattle/xebow/issues/66)
- Any time someone registers the engine can call the paint function as part of registration. [#80](https://github.com/ElixirSeattle/xebow/issues/80)
