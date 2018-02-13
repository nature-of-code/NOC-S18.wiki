## Assignment: Choose one or create your own.
* Rework your motion sketch from week 1 using vectors (`PVector` in Processing, `p5.Vector` in p5).  Try incorporating the concept of _forces_ into the environment by affecting _only_ the acceleration.   Create a formula for calculating a dynamic acceleration, one that changes over time based on any number of factors.  What happens if you make more than one object via an array.
* Using forces, simulate a helium-filled balloon floating upward (and bouncing off the top of a window).  Can you add a wind force which changes over time, perhaps according to Perlin noise?
* Create an example where instead of objects bouncing off the edge of the wall, an invisible force pushes back on the objects to keep them in the window. Can you weight the force according to how far the object is from an edge, i.e. the closer it is, the stronger the force?   
* Create pockets of air resistance / friction in a p5 sketch. Try using circles instead of rectangles, i.e. pockets of mud (or ice).  What if you vary the strength (drag / friction coefficient) of each circle? What if you make some of them the opposite of drag—i.e., when you enter a given pocket you actually speed up instead of slow down?
* Research a force not covered in class and implement it as a vector.
* Use the concept of forces to visualize some input (could be data, literal example would be get windspeed online and translate to a wind force in p5, but feel free to think more abstractly)
* Build a sketch that has both "Movers" and "Attractors".  What if you make the Attractors invisible?  Can you create a pattern / design from the trails of objects moving around attractors?  See the [Metropop Denim project by Clayton Cubitt and Tom Carden](http://processing.org/exhibition/works/metropop/) for an example. I also [made this p5.js coding challenge video](https://youtu.be/OAcXnzRNiCY?list=PLRqwX-V7Uu6ZiZxtDDRCi6uhfTH4FilpH) and corresponding [source code](https://github.com/CodingTrain/Rainbow-Code/tree/master/CodingChallenges/CC_56_attraction_repulsion) which you could use as a starting point.
* Model the [terminal velocity of a cat](http://www.radiolab.org/story/94843-taking-plunge/).

### Directions
* Document your work on the web and link to it below.  
* Try to post by 10am the day of class if at all possible.
* Add a question below!

### Questions
* your question here -- your name (optional)
   * an answer will appear here
* Going through [this example](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/blob/master/chp01_vectors/NOC_1_11_motion101_acceleration_array/mover.js ) I don't understand the purpose behind using p5.Vector in the update function rather than a createVector function. What are the functional differences between the two methods? Is one a local and the other a global variable? Or does one variable last perpetually, while the other is a momentary instance? -- Sam 
* Can we talk a little about elastic collisions? A ball/particle colliding with an immoveable object is pretty simple, but when there's mass and velocity involved, the math gets a little intense and then translating that math into code is getting difficult. -- Lucas
* I followed along with [this example](https://github.com/CodingTrain/Rainbow-Code/tree/master/CodingChallenges/CC_59_Steering_Text_Paths) in which acceleration is reset & re-calculated each frame.  I am trying to adapt the fleeing function to model wind blowing sand away, in which it takes time for wind to overcome each grain's friction and only then do they accelerate.  I am having trouble understanding how to have a force increase over time (so that it can overcome friction).  I am generally a bit confused about how we understand time as defined by frame rate.... 
* A short description about these syntaxes: 
acceleration.mult(0);
 gravity.mult(n.mass);
 Also what is the general strategy for using a default number in formula? like 1 to Normal force -Zohreh

### Post your work
* Name -- [project name](project url) 
* Yu-Hao --[Click to create crazy walkers](http://alpha.editor.p5js.org/yuhaokosteven/sketches/Ske88RUUf)
* Tong --[Strange Attractor](http://tornote.com/Nature-Of-Code/noc02-force/)
* Sam -- [Playing with vectors](http://www.samuelchasan.com/nature-of-code/2018/2/5/playing-with-vectors)
* Lucas -- [Bouncy Balls in a Rotating Box](http://chung.work/blog/2018/02/spinning-box-full-of-bouncy-balls/)
* James -- [Attract&Repel](https://alpha.editor.p5js.org/pondjames007/sketches/SyOOAVILM), 
 [Blog Post](http://www.jhjameshuang.com/blog/noc/attract-repel/)
* Zahra --[blog post, vectors](https://wp.nyu.edu/zahra_k_itp/the-nature-of-code/)
* Yeonhee -- [Elastic Forces & Frictions](https://github.com/yeony102/noc2018/tree/master/Week02)
* Zohreh -- [Waterfall](https://wp.nyu.edu/zohreh/2018/02/06/week-2-3/)
* Lin -- [Attractors](https://linzhangcs.github.io/blog/natureofcode/2018/02/05/attractor.html)
* Jesse --[perlinAttractors](http://alpha.editor.p5js.org/jps723/sketches/B1aYJ088z)
* Effy -- [Blog Post](https://effyfan.wordpress.com/2018/02/04/w2-vector-and-force/), [Balloon with Noisy Wind](https://alpha.editor.p5js.org/effyfan/sketches/HyxrIRNLM)
* Aidan -- [Force Vectors](https://www.aidanjnelson.com/posts/nature-of-code/2018.02.05-forces-and-vectors/)
* Alice -- [Attraction/Repulsion](http://www.alicehgsun.xyz/nature-of-code/attraction-repulsion/)
* Dominick -- [Updrafts](https://patchbae.github.io/Fan-Lines/)
* Kai --
* Heng -- [Some Tests](http://www.stardusteleven.com/2018/02/05/noc-week-2-physics-engine/)
* Simon -- [Forces](https://simonmarqvard.github.io/NOCweek2/)
* Yen --[helium-filled balloon floating](https://web.hosting.nyu.edu/nature-of-code/helium-filled-balloon-floating/)