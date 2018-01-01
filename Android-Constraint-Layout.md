[Good Video to see...to learn](https://www.youtube.com/watch?v=rzmB3UxxhaA&t=21s)

**Important concepts of constraint layout:**
1. Baseline constraints
2. Bais
3. Chains (Horizontal or Vertical) --- can replace completely the weight part of Linear Layout.
4. GuideLine --- to provide the guidelines for overall page...8dp or 16dp
5. Barriers
6. Group --- to show or hide the number of elements simultaneously.
7. Dimensions
8. **Very Important: If you make top and bottom constraint to the same point...it will come out as a center constraint.**

**Points to note:**
1. As nesting increases ==> performance slow down.
2. Animations are also tricky with nested layouts.
3. How the views get draws on the screen in the Android: Four Steps:
* Inflation
* Measure - onMeasure() - uses depth-first traversal
* Layout
* Draw

4. Linear Layout --- can use weight (but please avoid this.). Weights on linear layout needed multiple measure/layout passes before drawing the views.
5. Relative Layout ---  the problem with relative layout is, it needs to do 2 layout process...twice to see where the element needs to be positioned.
6. Constraint Layout --- linear in hierarchy --- good for performance.

**Performance Tools**:
1. Hierarchy Viewer
2. Layout Inspector (in-built for Android Studio but less feature than Hierarchy Viewer)
3. GPU Overdraw (device built-in)
4. Profile GPU Rendering --- cool one --- device in-built

60FPS --- 16 ms per frame.