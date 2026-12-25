# Backlog

Planned work, not started yet. When an item ships, remove it from here and add it to `CHANGELOG.md`.

- [ ] Add Lusion's scroll sync approach: https://github.com/lusionltd/WebGL-Scroll-Sync
- [ ] Hidden tab: the time jumps when you come back, connect the `Timer` to the document (`timer.connect(document)`)
- [ ] Skip the render when the scene is empty
- [ ] `tracker.setElement(el)`: change the element of a `Tracker`, to keep an object alive between two visits to a page
- [ ] `destroy()`: release the WebGL context at once with `gl.forceContextLoss()`, now it waits for the browser. It matters with several instances created and destroyed
- [ ] Resources: free the files of one page, now `dispose()` frees all of them
- [ ] Resources: import the decoders only if needed (`DRACOLoader`, `KTX2Loader`, `HDRLoader`), with a dynamic `import()` in `addSupport()` as `gainmap` already does. Now they are always in the bundle, even with no support enabled: about 28 KB gzip, 24 of them from `KTX2Loader`
- [ ] Restructure the loop, remove the `gsap` dependency if possible (the loop currently runs on `gsap.ticker`)
