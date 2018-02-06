1. Review [week 1 materials](https://github.com/shiffman/NOC-S18/tree/master/week1)
1. Sign up for the [class mailing list](https://groups.google.com/a/itp.nyu.edu/forum/#!forum/natureofcode). 
1. Using the random walker as a model, develop a program that experiments with motion. Some ideas we talked about in class (and more).
   * Use a random walker to "paint" colors.
   * Try a walk in 3D, for example: [http://en.wikipedia.org/wiki/Quantum_Cloud](http://en.wikipedia.org/wiki/Quantum_Cloud).
   * Create a random walker with dynamic probabilities.  For example, can you give it a 50% chance of moving in the direction of the mouse?
   * Try using `p5.Vector` or `PVector` to create a random "velocity" for the walker. What happens if you vary the length of each step in addition to the direction?
   * Gaussian random walk is defined as one in which the step size (how far the object moves in a given direction) is generated with a normal distribution.  Implement this variation of our random walk.
   * Try implementing a [self-avoiding walk](http://en.wikipedia.org/wiki/Self-avoiding_walk).
   * Try implement the random walk known as [a Levy Flight](http://en.wikipedia.org/wiki/L%C3%A9vy_flight).
   * Create an array of `Walker` objects. Try adding a new object when you click the mouse.
   * Use the random walker as a template to simulate some real-world "natural" motion. Can you develop a set of rules for simulating that behavior? Ideas: nervous fly, hopping bunny, slithering snake, etc.  Consider the challenge of using minimal visual design, i.e. black and white primitive shapes.  Can you give your "being" a personality?  Can it express emotions -- happiness, sadness, fear?  
   * Another way of thinking about the assignment is to apply the rules of motion to another medium of expression: sound, color, number, scale...
       * Walk through RGB or HSB space (as opposed to XYZ)
       * Walk through Pan, Amplitude, Pitch (as opposed to XYZ)
       * Plot an "orchestra" of instruments on an XY plane and move a melody through it like: [Rite of Spring](https://www.youtube.com/watch?v=lWotpIy0uTg) or [Bolero](https://www.youtube.com/watch?v=KK23BhEQVyU)
       * Create a constantly morphing creature shape using `createShape()` and `vertex()`. Play with how you change the number of vertices, anchor points.

### Directions
   * Document your work on the web and link to it below.  
   * If you are using Processing or some other offline tool, add a <b>copy</b> of your code to [our shared Google Drive folder](https://drive.google.com/open?id=1hidrA_VR5FBiU-wQ-5272Q1k4TyUs-0u).  If you are using the [p5.js web editor](alpha.editor.p5js.org) or other online editor like [codepen](http://codepen.io/), you do not need to share your code this way.
   * Try to post by 10am the day of class if at all possible.
   * Add a questions below!

### Questions
* your question here -- your name (optional)
   * an answer will appear here
* Do I have to use WEBGL for creating a 3D random walker? - Effy
   * Yes! Though other 3D libraries like [THREE.js](https://threejs.org/) could be used. Will make an example and post here.
* Is the RNG in p5.js real random or pseudo-randomness? - Heng
   * Pseudo-random! There are some interesting things you can do b/c of this using `randomSeed()` and `noiseSeed()`. Will make an example and post here.
* Is there a simple way to clone an instance of a class? - Lucas
   * No simple way, but I'll show how `JSON.parse(JSON.stringify(obj))` this can maybe work.
* A short description about these syntaxes 
acceleration.mult(0);
 gravity.mult(n.mass);
 The logical of set a default number like 1 to Normal friction -Zohreh

### Post your work
* Name -- [project name](project url) 
* Aidan -- [Image Walkers](https://aidan.netlify.com/posts/nature-of-code/2018.01.28-random-walker/) / [code](http://alpha.editor.p5js.org/AidanNelson/sketches/rkkKJ_pSz)
* Dominick --[Drunk Perlin Walker](https://patchbae.github.io/Drunk-Perlin-Walker/)
* Alice -- [Levy Flight](https://alicehgsun.github.io/NOC18/LevyFlight/)
* Heng -- [Mondrian Walker](http://www.stardusteleven.com/2018/01/29/noc-week-1-random-walker/)
* James -- [RandomWalker-SelfAvoiding](http://alpha.editor.p5js.org/pondjames007/sketches/r1ujoxtrM) / [Blog Post](http://www.jhjameshuang.com/blog/nature-of-code/random-walker-self-avoiding/)
* Jesse -- [Lévy Flight Score](https://jessesimpson.tumblr.com/tagged/noc) / [code](http://alpha.editor.p5js.org/jps723/sketches/By7oXKaBG)
* Lin -- [Random Growth](https://linzhangcs.github.io/blog/natureofcode/2018/01/10/randomwalker.html)
* Lucas --[Random Yarn](http://chung.work/blog/2018/01/random-yarn/)
* Sam -- [Random Walkers and Noise](http://www.samuelchasan.com/nature-of-code)
* Simon -- [Random walks](http://www.simonmarqvard.com/2018/01/30/nature-of-code-week-1-random-walker/)
* Tong -- [3d walk](http://tornote.com/Nature-Of-Code/noc01-random-walk/)
* Yen -- [Self-avoiding walk](https://web.hosting.nyu.edu/nature-of-code/self-avoiding-walk/)
* Yeonhee -- [Cat tracks](https://github.com/yeony102/noc2018/tree/master/Week01) 
* Yu-Hao -- [colorful walkers](http://alpha.editor.p5js.org/yuhaokosteven/sketches/HJ4dV9TSM)
* "Effy" Yue -- [Mycelium Walker](https://effyfan.wordpress.com/2018/01/28/w1-the-random-walker/)
* Zohreh --  [Playing with Waves](https://wp.nyu.edu/zohreh/2018/01/30/week-1/)
* Kai -- [Fake 3D Ball Of Yarn](https://alpha.editor.p5js.org/full/SJ9b3JRBG)
* Zahra --[Random walk painting](https://wp.nyu.edu/zahra_k_itp/the-nature-of-code/) 