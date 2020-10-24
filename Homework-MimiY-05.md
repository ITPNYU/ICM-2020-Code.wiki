## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   - [Trying to make lots of bouncing balls work with arrays](https://editor.p5js.org/icm4.0/sketches/2A500eWKi)
   - [Ball class](https://editor.p5js.org/icm4.0/sketches/zVY23T_6Y)
   - [Event-based programming: Click button to say hi!](https://editor.p5js.org/icm4.0/sketches/wIb00OMMQ)
   - [Miro](https://miro.com/app/board/o9J_kho9K1w=/)
   - [Mozilla Developers Network Documentation of the Web Application Programming Interface](https://developer.mozilla.org/en-US/docs/Web/API)

#### TEST YOURSELF
   * [Complete worksheet](https://docs.google.com/document/d/1LaYkUh0rMBPoCp98Xz3j6kyBdcZkmdl22eY2UJbOleo/edit?usp=sharing)

#### ASK
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

#### Questions ([example questions](Example-Questions))
   - Your questions here

### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2020-Media/blob/master/weeks/01_pixels.md)


***

# Week 6
* RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/06_objects.md)
   * [Rebecca's Question re: sumOfA() versus sumOfB()](https://discourse.itp.io/t/difference-between-two-codes-with-same-result/165)
   * [Portable add() function](https://editor.p5js.org/icm4.0/sketches/wAc80m9HG)
   * [Portable bounce() function](https://editor.p5js.org/icm4.0/sketches/p--XZWc-v)
   * [Array syntax](https://editor.p5js.org/icm4.0/sketches/uVvQH-Pg2)
   * [Generating 1, 3, 5... with a loop](https://editor.p5js.org/icm4.0/sketches/9F6KQ6Jij)
   * [Lots of balls with lots of arrays](https://editor.p5js.org/icm4.0/sketches/Oq8jLUQtF)
   * [Miro](https://miro.com/app/board/o9J_kiwsIZk=/)

* TEST YOURSELF
   * Complete the [Worksheet](https://docs.google.com/document/d/1SIcEaQf7pOZk2JILDiP5MX-iQHNKpsPTmVlHvXaSsbc/edit?usp=sharing)

* DO: 
   * Next week you will be presenting your own assignments. Time limit is 3 minutes. Focus on what's happening in your sketch computationally. Write out what you're going to say and prepare any diagrams that will help you explain what's going on. [See my demo video](https://drive.google.com/file/d/1AmhHdLk39jlOHPu3ZlvCUivD9soA58tx/view?usp=sharing) (It is much longer than the time you will have!)
      * Give yourself time to properly demo 1 aspect of your sketch. 
      * Explain 1 thing you learned in making your sketch.  Talk about what programming concept(s) you are using (e.g. objects and arrays, nested for loops, toggle logic, portable functions) 
      * Write down what you're going to say ahead of time. Prepare diagrams to help get your point across!
   * WHAT TO DO:
      * Design a sketch that has lots of something (balls, sheep, eyes) using either arrays or arrays and objects.
      * IF you are already working with classes/objects and arrays:
         1. Re-organize / break-down your classes into the "smallest functional units" possible.
         1. Try different ways to have your objects "communicate" with each other in some way.
      * In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);
  
  // A single object
  apple.chop();
  // Another object
  orange.peel();
  
  // Calling a function on all of the objects in an array
  for (var i = 0; i < grapes.length; i++) {
    grapes[i].pluck();
  }
}
```

* READ / WATCH
   * [Videos 8.1-8.10](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)(~2 hours)
      * There's a lot, so if it's too much new information, just focus on the basics, videos 8.1, 8.2, 8.4 (~30 minute)
   * [More resources from syllabus](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   * p5.dom section of Chapter 13.4-13.6 in Getting Started with P5.js

* Examples
   * [Video Examples](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/08)
   * [Getting Started with p5.js Chapters 13_05 + 13_06](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

* ASK
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
 
* Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Zhaozhi Liu--[Art](https://editor.p5js.org/zhaliu20/sketches/fiTiYx55O),[Blog](https://wp.nyu.edu/tischschoolofthearts-joelzz1995/week-6/)
   * Eamon -- [Blog Post](http://wp.nyu.edu/eamon_goodblog/2020/10/21/modular-sequencer-icm-week-6/), [Sequencer](https://editor.p5js.org/EamonGoodman/sketches/geEX9jVHt)
   * David Leyva -- [Blog Post](https://wp.nyu.edu/davidaleyva/week-6/), [Midterm Sketch](https://editor.p5js.org/David9297/sketches/C0BAR319K)
   * LIU EN TUNG--[Blog Post](https://mini84928.wixsite.com/mysite/post/the-snowy-day-icm-w6), [The Snowy Day](https://editor.p5js.org/ENTUNG/sketches/-1Yy_VzAY), [The Snowy Day 2](https://editor.p5js.org/ENTUNG/sketches/tgfCHm55E)
   * Daniel Rautenbach --[Blog Post](https://www.notion.so/danielrautenbach/Morphing-Typography-fd6b93aa6e43455a815249e4c5825239), [Life & Death Sketch](https://editor.p5js.org/darnyill/sketches/sT85d52Ob)
   * Todd Whitney [Sketch ](https://editor.p5js.org/raretodd/sketches/aLidrVg0E)
   * Morgan Chen [Moiré Circles](https://editor.p5js.org/princemorgan/sketches/UvDButqng)
   * Lilo [MeetTheKnit](https://editor.p5js.org/Llio2493/sketches/nxNPqlFY0)
   * Anh -- [Kaleidoscope](https://editor.p5js.org/MA2596/sketches/5x2eJf7A2) or[ exploding flowers](https://editor.p5js.org/MA2596/sketches/qA28RKBLN)
   * Tinrey --[sketch](https://editor.p5js.org/tinreywang/sketches/RDQ2rDtZp)
   * Nick -- [sketch](https://editor.p5js.org/nbossn/sketches/0oh0rxELj), [blogpost](https://www.notion.so/ICM-Week-6-36cb70ca6e8f403d81676b0879641711)
   * Weiwei -- [Sketch](https://editor.p5js.org/wz2044/sketches/ilB7q8FpZ) , [blog](https://wp.nyu.edu/tischschoolofthearts-weiweizzz/icm-week-6/)
   * Wasif - [Sketch](https://editor.p5js.org/wasifhyder/sketches/zxFxZWerw)


***

## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md)
   * [Checkerboard](https://editor.p5js.org/icm4.0/sketches/O4Dtwdaxo)
   * [% for timing](https://editor.p5js.org/icm4.0/sketches/kKjnvj-Gq)
   * [What is a function?](https://editor.p5js.org/icm4.0/sketches/pFTvbz_wF)
   * [Functionalizing bouncing ball](https://editor.p5js.org/icm4.0/sketches/CYMHtZApe)

* TEST YOURSELF: Complete [Worksheet 5](https://docs.google.com/document/d/1fXy9GpqIG26QmFfbf8G4YfQJ1ORXb0aa5j5RiuvWmM8/edit?usp=sharing)

* DO: The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more): 
     - Reorganize "groups of variables" into objects. | [How to do this.](https://www.youtube.com/watch?v=-e5h4IGKZRY)
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design multiple times with different arguments.
     - If you are feeling ambitious, try embedding a function into an object.

* READ / WATCH
   - [Videos 2.3, 6.1-6.3, 7.1-7.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~2h 15m)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* Examples
   - [Week 4 Examples](https://github.com/ITPNYU/ICM-2020/blob/master/weeks/04_functions.md)
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other 
   * Tinrey Wang -- [Blog Post](https://www.notion.so/Functions-Objects-Arrays-36d7933246b4422da11bfc3d2181f28b), [CrayonMan](https://editor.p5js.org/tinreywang/sketches/GOJ-K1eWK)
   * David Leyva -- [Blog Post](https://wp.nyu.edu/davidaleyva/week-5/), [Week 5 Sketch](https://editor.p5js.org/David9297/sketches/YphVFaLZT)
   * Weiwei Zhou - [Week 5 Sketch](https://editor.p5js.org/wz2044/sketches/JcIf01RWF)
   * Morgan Chen -- [Reorganized Sketch](https://editor.p5js.org/princemorgan/sketches/QMt1ZZ_tw)
   * Zhaozhi Liu--[Reorganized Sketch](https://editor.p5js.org/zhaliu20/sketches/_TKoCdVaR)
   * LIU EN TUNG--[Blog Post](https://mini84928.wixsite.com/mysite/post/make-it-function-icm-w5), [Reorganized Sketch](https://editor.p5js.org/ENTUNG/sketches/Vb6YyLoKX)
   * Eamon Goodman -- [Blog Post](https://wp.nyu.edu/eamon_goodblog/2020/10/14/carousel-revisited-icm-week-5/), [LiloandEamon v2](https://editor.p5js.org/EamonGoodman/sketches/Y5sgqDHfZ)
* Anh -- [Reorganised Sketch](https://editor.p5js.org/MA2596/sketches/ayHHrS5wx)
* Wasif - [Reorganised Sketch](https://editor.p5js.org/wasifhyder/sketches/_gl0KU-C-)
* Todd Whitney--[Blog Post](https://wp.nyu.edu/itptodd/week-5/)/[Sketch ](https://editor.p5js.org/raretodd/sketches/ytCGjFOBY)
* Nick Boss -- [Blog Post](https://www.notion.so/ICM-Week-5-451083b12a6c44a2a209620927ed33fc), [MS Paint 2.0](https://editor.p5js.org/nbossn/sketches/-ly6SYaCf)
* Lilo -- [Reorganized Sketch](https://editor.p5js.org/Llio2493/sketches/-oIIEcOwL)  
* Daniel -- [Reorganized Self Portrait](https://editor.p5js.org/darnyill/sketches/tsSyYDVlL)  |  [Blog Post](https://www.notion.so/danielrautenbach/Getting-into-Functions-5e5d586404674219a8a6fa6eca3d35a5)


***
## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/04_loops.md)
   * [Leave the Light On](https://editor.p5js.org/icm4.0/sketches/3TgiknDXU)
   * [Deriving Bouncing Ball](https://editor.p5js.org/icm4.0/sketches/2_iBovi3q)
   * [Miro Board](https://miro.com/app/board/o9J_kkUeLEg=/)
   * [Loop as Counter](https://editor.p5js.org/icm4.0/sketches/aqm59Md0A)
   * [Counting Pixels versus Columns](https://editor.p5js.org/icm4.0/sketches/VX1SZC-v6)
   * Worksheet answers to questions we didn't cover in class:
      * [Q3: Code your own slider](https://editor.p5js.org/icm4.0/sketches/qGNranJ-J)
      * [Q5: Sync bouncing the ball with bouncing the color without using map()](https://editor.p5js.org/icm4.0/sketches/ZUfrOWdjl)

     
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1-6c8S_7GDtQyHAjPXZx5LlIz-J4wTir15nviWrPSwx0/edit?usp=sharing)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~40min) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Tinrey Wang -- [Blog](https://www.notion.so/Intro-to-Computational-Media-fdd39df037d444758455d4f797182f8f), [Sketch](https://editor.p5js.org/tinreywang/sketches/4IwXlWzn8)
   * LIU EN TUNG -- [Blog](https://mini84928.wixsite.com/mysite/post/loooooooop-icm-w4), [Rainy Day](https://editor.p5js.org/ENTUNG/sketches/lHcOa11At)
   * Todd Whitney --[Blog](https://wp.nyu.edu/itptodd/week-4-do/), [Sunrise Sketch ](https://editor.p5js.org/raretodd/sketches/8QTuedaM-)
* Anh Le -- Blog, [Bombed](https://editor.p5js.org/MA2596/sketches/I0IIXRLDW)
* Wasif [Blog](https://www.notion.so/wasifhyder/p5-js-Week-4-a59f68b3866c43098696c852f8914e0f), [Sketch](https://editor.p5js.org/wasifhyder/sketches/jn6zRw_QR)
* Morgan Chen [Sketch](https://editor.p5js.org/princemorgan/sketches/SxF5hlnMf)
* Weiwei Zhou [Sketch](https://editor.p5js.org/wz2044/sketches/dlDjm6M7N) [Blog](https://wp.nyu.edu/tischschoolofthearts-weiweizzz/icm-week-4/)
* David Leyva -- [Blog Post](https://wp.nyu.edu/davidaleyva/week-4/), [Week 4 HW](https://editor.p5js.org/David9297/sketches/33yLjM0u_)
* Lilo -- [Blog post](https://lirazpprimo.wixsite.com/lilosblog/post/week-4-loops-and-repetition), [Sketch](https://editor.p5js.org/Llio2493/sketches/hgvxB5bz4)
* Nick -- [Blog post](https://www.notion.so/ICM-Week-4-20f8b54124714105ab50419137a1511a), [Sketch](https://editor.p5js.org/nbossn/sketches/3LDu57S7F)
* Zhaozhi Liu-[sketch](https://editor.p5js.org/zhaliu20/sketches/qrXez5Wrt),[Blog](https://wp.nyu.edu/tischschoolofthearts-joelzz1995/week-4/)
* Eamon Goodman --  [Blog](https://wp.nyu.edu/eamon_goodblog/2020/10/07/icm-week-4/), [Sketch](https://editor.p5js.org/EamonGoodman/sketches/s0l2bzNUJ)
* Daniel Rautenbach -- [sketch](https://editor.p5js.org/darnyill/sketches/vgeBgLlcF)
***

## Week 3
* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/03_interaction.md)
   * [Responsive Rectangle Easing Towards The Mouse](https://editor.p5js.org/icm4.0/sketches/dwpxRxnK_)
   * [Miro Board](https://miro.com/app/board/o9J_kk39plk=/)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1vEceoPCgGZ4XouyzewaYVDn_1KS3ErCcv3n6N0t8BSM/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Can you tie your two ideas together with an interface control element? 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.


* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~25min) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

 
#### Homework Links: 1 Sketch Per Pair
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code) -- any other comments
    Team members:
   *Zhaozhi Liu, Todd Whitney- https://editor.p5js.org/zhaliu20/sketches/Ps8060Auw
   * LIU EN TUNG & Daniel Rautenbach - [Collab Sketch](https://editor.p5js.org/darnyill/sketches/HLiCKShEg) | [EN TUNG's Post](https://mini84928.wixsite.com/mysite/post/it-s-time-to-play-icm-w3) | [Daniel's Post](https://www.notion.so/danielrautenbach/Collaboration-with-En-Tung-8052d1b3f4954172ad118f6915534387)
* Weiwei & Anh - [Collab Sketch](https://editor.p5js.org/MA2596/sketches/zwDsJfonQ) | [Anh's Blog](https://wp.nyu.edu/anh/2020/09/30/week-3/) | [WeiWei's Blog](https://wp.nyu.edu/tischschoolofthearts-weiweizzz/icm-week-3/)
* Lilo and Eamon - [Collab sketch](https://editor.p5js.org/EamonGoodman/sketches/qJQOPc6IT) | [Lilo's blog](https://lirazpprimo.wixsite.com/lilosblog/post/week-3-animation-motion-and-interaction) | [Eamon's blog](https://wp.nyu.edu/eamon_goodblog/2020/09/30/carousel-chaos-week-3/)
* Tinrey and Wasif - [Collab Sketch](https://editor.p5js.org/wasifhyder/sketches/YQXqkV1Im) | [Tinrey's Blog](https://www.notion.so/Class-3-9-23-2020-cdf32318973c468c889d8ec7d9c4e4cf) | [Wasif's Blog](https://www.notion.so/wasifhyder/Rule-Based-Animation-Sketch-90b99046b66943d896838afe9317841b)
**
* David Leyva and Morgan Chen -- [David's Blog Post](https://wp.nyu.edu/davidaleyva/week-3/), [Collab Sketch](https://editor.p5js.org/David9297/sketches/NNdzEmc6o)

## Week 2

* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [Variables](https://editor.p5js.org/icm4.0/sketches/cynxaXMzR)
   * [Responsive Rectangle](https://editor.p5js.org/icm4.0/sketches/zRTTG3zeH)
   * [Miro Board](https://miro.com/app/board/o9J_klNkFHw=/)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1kjbl8MUYW4ssTZ-2emGEl1NtkgWZ03nhWVKTfKSkwho/edit?usp=sharing) Post a url to your answers on the Google Doc.

* DO: 
   * Create a sketch that includes (all of these):
      * 1 element controlled by the mouse.
      * 1 element that changes over time, independent of the mouse.
      * 1 element that is different every time you run the sketch.
   * e.g. Try refactoring your Week 1 HW by removing all the hard-coded numbers except for createCanvas(). Have some of the elements follow the mouse. Have some move independently. Have some move at random. 
   * e.g. Do the above but change color, alpha, and/or strokeWeight instead of position. 
   * Or make something new!

* WATCH, READ, RUN CODE:
   * Watch Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) ~1hr | [Get Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Getting Started with p5: Chapter 5 (Response). | [Get Code](https://github.com/lmccart/gswp5.js-code)
   * Go further with Transformations (Optional)
      * [Video Tutorials 9.1-9.3](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md#tutorials-transformations)
      * Getting Started with p5: Chapters 6 (Transformations) and 8.10-8.15 (More complex motion)

* ASK
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm005_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)


#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * zhaozhi --WEEK 2 https://editor.p5js.org/zhaliu20/sketches/_TKoCdVaR
   * Tinrey Wang -- [Blog Post](https://www.notion.so/Week-2-fd0ef8ef474e41d699fbc42707647299), [Clubbing??](https://editor.p5js.org/tinreywang/sketches/7T9U98W9K)
   * Weiwei Zhou -- https://editor.p5js.org/wz2044/sketches/cs1TvNNt6 【blog】http://wp.nyu.edu/tischschoolofthearts-weiweizzz/icm-week-2/
   * Eamon Goodman -- [blog post](https://wp.nyu.edu/eamon_goodblog/2020/09/23/venusian-rises-icm-week-2/), [press for gas](https://editor.p5js.org/EamonGoodman/sketches/N5NVhA2Mu)
   * Lilo (Liraz Primo) -- https://editor.p5js.org/Llio2493/sketches/-oIIEcOwL
   * David Leyva -- [Blog Post](https://wp.nyu.edu/davidaleyva/week-2/), [Self-Portrait Part 2](https://editor.p5js.org/David9297/sketches/MiChqmoPH)
   * Wasif - [Blog Post](https://www.notion.so/wasifhyder/p5-Sketch-Week-2-7d98635a003c4be9809043ea364a52c3) | [Sketch](https://editor.p5js.org/wasifhyder/sketches/kAUI9KYmO)
   * LIU EN TUNG - [Week2 Blog](https://mini84928.wixsite.com/mysite/post/let-s-move-icm-w2) | [Painting board](https://editor.p5js.org/ENTUNG/sketches/4ZqWo0ouw)
   * Morgan Chen -- [Vampira2](https://editor.p5js.org/princemorgan/sketches/8jjFmFmm1)
   * Nick Boss -- [Blog Post](https://www.notion.so/ICM-Week-3-35d46d55dd4c42fab9018aa747dadf45) | [Pikachu Perlin Painter](https://editor.p5js.org/nbossn/sketches/n7Oax5OXc)
   * Todd Whitney--[Blog to Come] | https://editor.p5js.org/raretodd/sketches/wtCdTFSQv
   * Daniel Rautenbach -- [Blog Post](https://www.notion.so/danielrautenbach/Basics-of-movement-and-interaction-f5d132ba5c89411ab99271f8153c3c47) | [Animated Self Portrait](https://editor.p5js.org/darnyill/sketches/vwZKuqjxF)

***

# Week 1
* RESOURCES FROM CLASS:
   * [Miro Board](https://miro.com/app/board/o9J_kmIKDEM=/)
   * [One Perfect Cube](http://www.florianjenett.de/one-perfect-cube/)
   * [Interaction of Color](https://www.google.com/search?q=interaction+of+color&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjkkfLkk9rrAhXDoHIEHbO-Dv0Q_AUoAnoECDYQBA&biw=1041&bih=928) | [2, 3 or 4 colors?](https://editor.p5js.org/icm4.0/sketches/4MpL1NJtd) | [2, 3 or 4 colors?](https://editor.p5js.org/icm4.0/sketches/4MpL1NJtd)
   * [Brilliance of Dwarf Fortress](https://www.nytimes.com/2011/07/24/magazine/the-brilliance-of-dwarf-fortress.html)
   * [setup() and draw()](https://editor.p5js.org/icm4.0/sketches/Wm6nBWh6n)

* SET UP:
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1-DST8Dp1va-El2nG-LIcVRrJq1fU9i0nmID1NOCfwdM/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2020-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1.1 - 1.6](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~1h 15m) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~30m) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5) in the ICM Category. Tag your question icm005 and I will be alerted.  with the tag _creativecoding_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)


### Add Your Homework
* Boaty McBoatface -- [blog post](url to blog), [zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS) -- any other comments
* Wasif Hyder -- [Self Portrait](https://www.notion.so/wasifhyder/Assignment-1-Self-Portrait-10284f007f6d4278a50165fa3a184c6c), [How Computation Applies to my Interests](https://www.notion.so/wasifhyder/How-Computation-Applies-to-my-Interests-14e26f3ce67e40349c88b10b09accb03)
* Morgan Chen -- [Blog Post](https://chenmdesign.com/itpblog/?p=108), [vampira](https://editor.p5js.org/princemorgan/sketches/BamvMJC5m)
* Weiwei Zhou -- [ICM WEEK 1 ](https://wp.nyu.edu/tischschoolofthearts-weiweizzz/week-3/)
* Zhaozhi Liu -- [ICM WEEK 1 ](https://wp.nyu.edu/tischschoolofthearts-joelzz1995/week-1/)
* Lilo(Liraz Primo) -- [ICM WEEK 1](https://lirazpprimo.wixsite.com/lilosblog/post/first-week-setup-and-draw-2-3-or-4-colors)
* Todd Whitney -- [Blog Post](https://wp.nyu.edu/itptodd/week-one-selfie/), [Self Portrait](https://editor.p5js.org/raretodd/sketches/dwqMGncux)
* LIU EN TUNG -- [The first-week blog post](https://mini84928.wixsite.com/mysite/post/icm-w1), [Purple me](https://editor.p5js.org/ENTUNG/sketches/3OowWM33M)
* Anh Lê -- [ICM WEEK 1](https://wp.nyu.edu/anh/2020/09/16/intro-to-computational-media-week-1/), [Self-portrait](https://editor.p5js.org/MA2596/sketches/rAln6YFz6)
* Tinrey Wang -- [ICM Blog](https://www.notion.so/Week-1-30df380c7cc949d697fb484ef57c5cdf),
* David Leyva -- [ICM Blog Post](https://wp.nyu.edu/davidaleyva/week-1/), [ICM Blog URL](https://wp.nyu.edu/davidaleyva/category/icm/), [Self-Portrait](https://editor.p5js.org/David9297/sketches/LdBxXdR4m),
* Nick Boss -- [ICM Week 1](https://www.notion.so/ICM-Week-1-1e891691f1e043b79557826a9f62d0cf)
* Daniel Rautenbach -- [Blog Post & Portrait](https://www.notion.so/danielrautenbach/How-Computation-Applies-to-my-Interests-57f03339a524476f9ccd97ae49bd10eb)
* Eamon Goodman -- [Blog Post](https://wp.nyu.edu/eamon_goodblog/category/intro-to-computational-media/), [Venusian Life](https://editor.p5js.org/EamonGoodman/sketches/K_PolW4Gp), [Bonus Venus](https://editor.p5js.org/EamonGoodman/sketches/EMAnBmPUp)

***

