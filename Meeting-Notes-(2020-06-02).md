Brainstorming
- An animation could start as a seed which has a motion vector and color vector.
- Pixel-based animations could use [keyframes](https://en.wikipedia.org/wiki/Key_frame) and [tweening](https://en.wikipedia.org/wiki/Inbetweening#:~:text=Inbetweening%20or%20tweening%20is%20a,smoothly%20into%20the%20second%20image).
- Does [chameleon](https://hex.pm/packages/chameleon) in its current state help us with pixel blending?
- `Animation` vs `Effect` - Should frame-based animations be a different system than the math-based animations?
- Should an animation have a black box state field that it can store state in that nothing else can access?
- Animations as a black box in general?
  - The overall consensus seems to be yes, conceptually.
  - Implementation: Should an animation be a GenServer?
    - Pro: It could be a completely isolated component that can store its own internal state and emits messages (frames) to be rendered.
    - Con: Emitting messages introduces concurrency between an animation and the renderer and leaves the frames to the mercy of the scheduler (unpredictable timing -- and ordering if we support multiple animations running at once).

## Action Items
- Spike some of the ideas from today's call.

## Resources
- [QMK animation implementation](https://github.com/qmk/qmk_firmware/blob/master/quantum/rgb_matrix_animations/solid_reactive_nexus.h)
- [QMK effect runners](https://github.com/qmk/qmk_firmware/tree/master/quantum/rgb_matrix_runners)