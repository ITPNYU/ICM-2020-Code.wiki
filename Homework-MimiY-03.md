## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   - [Trying to make lots of bouncing balls work with arrays](https://editor.p5js.org/icm4.0/sketches/2A500eWKi)
   - [Ball class](https://editor.p5js.org/icm4.0/sketches/zVY23T_6Y)
   - [Event-based programming: Click button to say hi!](https://editor.p5js.org/icm4.0/sketches/wIb00OMMQ)
   - [Miro](https://miro.com/app/board/o9J_kiYh_tU=/)
   - [Mozilla Developers Network Documentation of the Web Application Programming Interface](https://developer.mozilla.org/en-US/docs/Web/API)

#### TEST YOURSELF
   * [Complete worksheet](https://docs.google.com/document/d/16lzsRvX7f0hTVJ9KYxeRhaDnL9bZCblyA4w7BFyDMY8/edit?usp=sharing)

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
   * [Rebecca's Question re: add() function](https://discourse.itp.io/t/difference-between-two-codes-with-same-result/165)
   * [Portable add() function](https://editor.p5js.org/icm4.0/sketches/wAc80m9HG)
   * [Portable bounce() function](https://editor.p5js.org/icm4.0/sketches/p--XZWc-v)
   * [Array syntax](https://editor.p5js.org/icm4.0/sketches/uVvQH-Pg2)
   * [Lots of balls with lots of arrays](https://editor.p5js.org/icm4.0/sketches/Oq8jLUQtF)
   * [Miro](https://miro.com/app/board/o9J_kioIeX0=/)

* TEST YOURSELF
   * Complete the [Worksheet](https://docs.google.com/document/d/1Cjqax0OLTwrtR8hMEKgspY12zR1Lg5xLQheCKKFmuzE/edit?usp=sharing)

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
   * Nick Parisi -- [Raining on Ooo](https://editor.p5js.org/NParisi/sketches/OSlGw1SEB)
   * Jingyuan Li -- [Pond](https://editor.p5js.org/Lea-0821/sketches/daW5Uslyn)
   * Zack Kampf -- [Week 6](www.kampfz.com/icm/2020/10/19/week-6),[Personal Logo](https://editor.p5js.org/zsk236/sketches/RAm8Nee8f)
   * Shannon Hu -- [Week6](https://wp.nyu.edu/shannonhu/icm-week6-blog-arrays/), [Snowing](https://editor.p5js.org/shannonhu96/sketches/liBQUfzPV)
   * Charlin -- [Witness](https://editor.p5js.org/CharlinWu/sketches/FXGRiUEno)
   * Marcel -- [blog](https://www.marcelwang.site/icm-w6/), Line Drawing [version 1](https://editor.p5js.org/MarcelWang/sketches/aSlkJDfvu), [version 2](https://editor.p5js.org/MarcelWang/sketches/5g-IBh4Qn)
   * Kyungah Kim -- [traffic](https://editor.p5js.org/kyungahkimitp/sketches/qHLs4IJ5I)
   * Stephanie Chen -- [ICM-Week6-Blog](https://stephaniechenitp.com/2020/10/20/icm-week6/), [Cherry Blossom & Snow](https://editor.p5js.org/stephaniechen55/sketches/bq1VDyoWa)
   * Rebecca Melman -- [Raining Petals](https://editor.p5js.org/rebox37/sketches/Kvv5k2FWq)
   * Sihan Zhang -- [Meteor Shower](https://editor.p5js.org/SihanZhang/sketches/81BhkSPXK)
   * Michael Zhou -- [Bouncing Tails](https://editor.p5js.org/MichaelZ/sketches/Rjg_38ADj)
   * Rachel Wang -- [Week 6](https://editor.p5js.org/yw4874/sketches/-we1edz1y)
   * Keunjung Bae --[Week 6](https://editor.p5js.org/kjbae0101/sketches/PV0xJVGV6)
   * Qiuyu Guo --[Fishing](https://editor.p5js.org/qguo1/sketches/NgT77SMpw)
   * Casta Zhu -- [Green lines](https://editor.p5js.org/CastaZ/sketches/j1PgaPfWP), [Green lines2](https://editor.p5js.org/CastaZ/sketches/RHPKMImo6)
   * Jung Huh -- [Final](https://editor.p5js.org/jhuh3226/sketches/581K3r_e7)
***

## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md)
   * [Checkerboard](https://editor.p5js.org/icm4.0/sketches/O4Dtwdaxo)
   * [% for timing](https://editor.p5js.org/icm4.0/sketches/kKjnvj-Gq)
   * [What is a function?](https://editor.p5js.org/icm4.0/sketches/pFTvbz_wF)
   * [Functionalizing bouncing ball](https://editor.p5js.org/icm4.0/sketches/CYMHtZApe)

* TEST YOURSELF
   - Complete the [Quiz](https://docs.google.com/document/d/1V2zeWFwicBIAdTHX73ymrRK11zcQ-0FN25-CfmZdZoI/edit?usp=sharing)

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
   * Sihan Zhang --[Week 5_self-portrait ver.2](https://editor.p5js.org/SihanZhang/sketches/oQvkxDTge)
   * Qiuyu Guo -- [ICM-Week5](https://editor.p5js.org/qguo1/sketches/RHNaDX_a5)
   * Zack Kampf --[Week 5](www.kampfz.com/icm/2020/10/10/week-5), [Week 5](https://editor.p5js.org/zsk236/sketches/_u4eiPsDV)
   * Nick Parisi -- [Week 5 Self Portrait](https://editor.p5js.org/NParisi/sketches/DRrY6bwTy)
   * Jingyuan Li -- [Week 5 - Rain](https://editor.p5js.org/Lea-0821/sketches/x7mOLX6KL)
   * Marcel Wang -- [Week 5 - self portrait](https://editor.p5js.org/MarcelWang/sketches/6RQ9CF4Xh)
   * Stephanie Chen -- [ICM-Week5-Blog](https://stephaniechenitp.com/2020/10/09/icm-week5/), [House Ver.2](https://editor.p5js.org/stephaniechen55/sketches/eadmmoLlh)
* Jung Huh -- [W5 Blog](http://junghuh.com/intro-to-comp-media-5/), [screenDrawing v.2](https://editor.p5js.org/jhuh3226/sketches/oam_JXhkp)
* Rebecca Melman -- [Week 5](https://editor.p5js.org/rebox37/sketches/a5MiWhnOn)
* CHARLIN -- [Week 5 ](https://editor.p5js.org/CharlinWu/sketches/4oMYUmI7F) 
* Shannon Hu -- [Week 5](https://editor.p5js.org/shannonhu96/sketches/a2IXJtsXt)
* Keunjung Bae --[Week 5](https://editor.p5js.org/kjbae0101/sketches/kkspIKg4Y)
* Kyungah Kim -- [week5](https://editor.p5js.org/kyungahkimitp/sketches/6PjYr7foA)
* Michael Zhou -- [Sunflower field](https://editor.p5js.org/MichaelZ/sketches/Y2tKnfER6)
* Rachel Wang -- [Week5](https://editor.p5js.org/yw4874/sketches/s9rXu1tHQ)
* Casta Zhu -- [Week5](https://editor.p5js.org/CastaZ/sketches/a6Y5BJ2UP)
***

## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/04_loops.md)
   * [Leave the Light On](https://editor.p5js.org/icm4.0/sketches/3TgiknDXU)
   * [Deriving Bouncing Ball](https://editor.p5js.org/icm4.0/sketches/2_iBovi3q)
   * [Miro Board](https://miro.com/app/board/o9J_kkXtoEs=/)
   * [Loop as Counter](https://editor.p5js.org/icm4.0/sketches/aqm59Md0A)
   * [Counting Pixels versus Columns](https://editor.p5js.org/icm4.0/sketches/VX1SZC-v6)
   * Worksheet answers to questions we didn't cover in class:
      * [Q3: Code your own slider](https://editor.p5js.org/icm4.0/sketches/qGNranJ-J)
      * [Q5: Sync bouncing the ball with bouncing the color without using map()](https://editor.p5js.org/icm4.0/sketches/ZUfrOWdjl)
     
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1C3p_3h8U0g9TrQRNvLuEwTKs06IjM_xF9rtZm-xjMus/edit?usp=sharing)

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
   * Zack Kampf/Shannon Hu -- [Week 4](www.kampfz.com/icm/2020/10/1/week-4), [ICM Week-4 Blog](https://wp.nyu.edu/shannonhu/icm-week-4-blog/), [Geometric Pattern](https://editor.p5js.org/zsk236/sketches/Jc_yOX-6Q)
* Michael Zhou -- [Week 4](https://www.michaelzhou.news/icm/week4), [Rings](https://editor.p5js.org/MichaelZ/sketches/ikQklfG79) -- Please view with a new window, as it the sketch might crash the window. lol
* Sihan Zhang -- [ICM_Week 4](https://editor.p5js.org/SihanZhang/sketches/C7M5OKFh7)
* Charlin/Rebecca -- [Week 4](https://editor.p5js.org/CharlinWu/sketches/AxJuZIb4H)
* Marcel Wang -- [Week 4](https://editor.p5js.org/MarcelWang/sketches/xU3KRjhB2)
* Nick Parisi -- [Week 4](http://wp.nyu.edu/spacethewhale/icm-week-4-loops/), [Turbo Color Cubes](https://editor.p5js.org/NParisi/sketches/dw8FeGkVm)
* Jung Huh -- [Week 4](http://junghuh.com/intro-to-icm-4/), [Time flies](https://editor.p5js.org/jhuh3226/sketches/l2jQ7MkT8)
* Jingyuan Li -- [Week 4 Blog](https://www.jingyuan-lee.com/intro-to-comp-media), [Ocean](https://editor.p5js.org/Lea-0821/sketches/LH3BYmLyw) 
* Qiuyu Guo/Casta Zhu -- [ICM WEEK4](https://editor.p5js.org/qguo1/sketches/wprVibJbY) ,[WEEK4](https://editor.p5js.org/CastaZ/sketches/0RE-TslhY)
* Rachel Wang -- [Week04](https://editor.p5js.org/yw4874/sketches/ezA0q-8qr)
* Kyungah Kim -- [repetitions](https://editor.p5js.org/kyungahkimitp/sketches/tvQ4hsBnZ)
* Keunjung Bae --[Week 04](https://editor.p5js.org/kjbae0101/sketches/KolNviCs9)
* Stephanie Chen -- [ICM-Week4-Blog](https://stephaniechenitp.com/2020/10/03/icm-week4/), [Geometric Pattern](https://editor.p5js.org/stephaniechen55/sketches/vUvBzmcxg)
* Zhaozhi Liu--[sketch](https://editor.p5js.org/zhaliu20/sketches/qrXez5Wrt), [blog](https://wp.nyu.edu/tischschoolofthearts-joelzz1995/week-4/)

*** 

## Week 3
* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/03_interaction.md)
   * [Responsive Rectangle Easing Towards The Mouse](https://editor.p5js.org/icm4.0/sketches/dwpxRxnK_)
   * [Miro Board](https://miro.com/app/board/o9J_kkqI1js=/)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1up5t06GOCVNFslDxQTrotHqdD83HZ-CGRDFPUQ_eQzc/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Can you tie your two ideas together with an interface control element? 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.
   

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~25min) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

 
#### Homework Links: 1 Sketch Per Pair
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code) -- any other comments
   * Zack Kampf/Sihan Zhang -- [Week 3](https://www.kampfz.com/icm/2020/9/27/week-3), [ICM Group Project](https://editor.p5js.org/SihanZhang/sketches/cYwJr2IqG)
   * Nick Parisi & Jingyuan Li -- [Week 3 Post](http://wp.nyu.edu/spacethewhale/icm-week-3/), [Group Project](https://editor.p5js.org/Lea-0821/sketches/7UbAHbfSR)
   * Stephanie Chen + Rebecca Melman -- [ICM-Week3-Blog](https://stephaniechenitp.com/2020/09/24/icm-week3/), [Group Sketch](https://editor.p5js.org/stephaniechen55/sketches/Txl2PlCkx)
   * Keunjung Bae + Qiuyu Guo -- [Group Project](https://editor.p5js.org/qguo1/sketches/OzSI_y_6J)
   * Kyungah kim & Shannon Hu -- [Group Sketch](https://editor.p5js.org/shannonhu96/sketches/EvEVKmHnM), [Week3 Blog](https://wp.nyu.edu/shannonhu/icm-week3-blog/)
   * Michael Zhou & Jung Huh -- [Week3 Blog](http://junghuh.com/intro-to-comp-media-3/), [Group Project](https://editor.p5js.org/MichaelZ/sketches/9q7tI_Evs)
* Michael Zhou - [Additional Week3 Blog](https://www.michaelzhou.news/icm/week3) -- group project see link above
* MarcelW & CharlinW -- [Week3 sketch](https://editor.p5js.org/MarcelWang/sketches/RqAEALH6V)
* CastaZhu & Rachel Wang -- [Week 3 Group Sketch](https://editor.p5js.org/CastaZ/sketches/9N9Wae3IX)
 
 
***

## Week 2

* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [p5 Variables](https://editor.p5js.org/icm4.0/sketches/x-Upyhfb8)
   * [Responsive Rectangle](https://editor.p5js.org/icm4.0/sketches/79s0JBAKd)
   * [Miro Board](https://miro.com/app/board/o9J_klAXgvQ=/)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1uJEyJh6DIEl_WOzHZrZ_vOYiJ6bVC1DBKzShZYlO3gU/edit) Post a url to your answers on the Google Doc.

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
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)


#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * Rachel Wang -- [ICM Week-2](https://editor.p5js.org/yw4874/sketches/K975a4ByI)
  * Charlin -- [week2](https://charlinwu.com/itp-garden-icm), [lookatyou](https://editor.p5js.org/CharlinWu/sketches/-wYbnxBK4)
  * Marcel Wang -- [ICM-week2](https://editor.p5js.org/MarcelWang/sketches/loBM1ujnu) , [blog](https://yiranwang.art/icm/)
  * Sihan Zhang -- [Sihan-ICM-Week2](https://editor.p5js.org/SihanZhang/sketches/XVwHlWaPe) 
  * Jingyuan Li -- [ICM-week 2 -blog](https://www.jingyuan-lee.com/intro-to-comp-media), [Work code](https://editor.p5js.org/Lea-0821/sketches/-XAeNTtHe)
* Jung Huh -- [ICM-W2-blog](http://junghuh.com/itp-intro-to-comp-media-2/), [W2 Assign](https://editor.p5js.org/jhuh3226/sketches/hYDT2R0To)
* Shannon Hu -- [ICM-week 2-blog](http://wp.nyu.edu/shannonhu/icm-week2-blog/), [button&circle](https://editor.p5js.org/shannonhu96/sketches/-cdag45Gh)
* Zack Kampf -- [Week 2](www.kampfz.com/icm/2020/9/21/week-2), [Mouse Ears 2](https://editor.p5js.org/zsk236/sketches/JusNk5bwg)
* Rebecca Melman - [Flower](https://editor.p5js.org/rebox37/sketches/9whe_c4YK) [Week 2 blog](https://rebeccamelman1.wixsite.com/itpblog/post/week-2-1)
* Qiuyu Guo - [ICM WEEK2](https://editor.p5js.org/qguo1/sketches/9O_Xsw0qp)
* Keunjung Bae - [blog](http://www.keunjungbae.com/2020/09/21/icm-week-02-refactoring-my-sketch/)/ [sketch](https://editor.p5js.org/kjbae0101/sketches/wXozgSp07)
* Michael Zhou - [ICM-Week2-Blog](https://www.michaelzhou.news/icm/week2), [attention](https://editor.p5js.org/MichaelZ/sketches/O_Y7TYxVS)
* Kyungah Kim -- [ICM WEEK2](https://www.kyungahkimitp.com/intro-to-comp-media/week-2), [portrait with variables] (https://editor.p5js.org/kyungahkimitp/sketches/wCt6mvswE)
* Stephanie Chen -- [ICM-Week2-Blog](https://stephaniechenitp.com/2020/09/19/icm-week2/), [HOUSE](https://editor.p5js.org/stephaniechen55/sketches/Phr1j_142)
* Nick Parisi -- [ICM Week 2 Blog](https://wp.nyu.edu/spacethewhale/icm-week-2/), [Fighting the Odds](https://editor.p5js.org/NParisi/sketches/uhaRx6Av2)

***

# Week 1
* RESOURCES FROM CLASS:
   * [Miro Board](https://miro.com/app/board/o9J_klgUvjs=/)
   * [One Perfect Cube](http://www.florianjenett.de/one-perfect-cube/)
   * [Interaction of Color](https://www.google.com/search?q=interaction+of+color&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjkkfLkk9rrAhXDoHIEHbO-Dv0Q_AUoAnoECDYQBA&biw=1041&bih=928) | [2, 3 or 4 colors?](https://editor.p5js.org/icm4.0/sketches/4MpL1NJtd)
   * [Brilliance of Dwarf Fortress](https://www.nytimes.com/2011/07/24/magazine/the-brilliance-of-dwarf-fortress.html)
   * [setup() versus draw()](https://editor.p5js.org/icm4.0/sketches/GnZwqV0S0)

* SET UP:
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1nFBb-GfcVSJdm19lT-1ERHGAYYWT7ZCtmpEDh411R7s/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2020-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1.1 - 1.6](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~1h 15m) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~30m) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK
      * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm003_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)


### Add Your Homework
* Boaty McBoatface -- [blog post](url to blog), [zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS) -- any other comments
* Nick Parisi -- [ICM- Week #1](http://wp.nyu.edu/spacethewhale/icm-week-1/), [ROBO ME](https://editor.p5js.org/NParisi/sketches/DRrY6bwTy)
* Shannon Hu -- [ICM Week-1 Blog](https://wp.nyu.edu/shannonhu/icm-week-1-blog/), [:o](https://editor.p5js.org/shannonhu96/sketches/nZzWWzXsF)
* Marcel Wang -- [ICM-WEEK1-BLOG](https://wp.nyu.edu/marcelblog/computational-media/), [-_^](https://editor.p5js.org/yiranwang/sketches/CnOwzdRHC)
* Zack Kampf -- [Week 1](http://www.kampfz.com/icm/2020/9/13/week-1), [Mouse Ears](https://editor.p5js.org/zsk236/sketches/JusNk5bwg)
* Michael Zhou -- [ICM-Week1-Blog](https://www.michaelzhou.news/icm/week-1), [OvO](https://editor.p5js.org/MichaelZ/sketches/O_Y7TYxVS)
* Kyungah Kim -- [self-portrait](https://editor.p5js.org/kyungahkimitp/sketches/7LPst7pHB)  / [week1 blog](https://www.kyungahkimitp.com/intro-to-comp-media/blog-post-title-one-ylsbk)
* Casta Zhu -- [ICM-Week1-blogpost](http://castazhu.com/icm-week-1/),[ ლ(╹◡╹ლ)](https://editor.p5js.org/CastaZ/sketches/kC7EkOBlJ)
* Jingyuan Li -- [ICM-Week1-blogpost] (https://www.jingyuan-lee.com/intro-to-comp-media)
* Stephanie Chen -- [ICM-Week1-Blog](https://stephaniechenitp.com/2020/09/13/icm-week1/), [ME](https://editor.p5js.org/stephaniechen55/sketches/WTmep8Zjk)
* Charlin Wu - [week 1 blog](http://charlinwu.com/itp-garden-icm), [$$$$](https://editor.p5js.org/CharlinWu/sketches/8eQVYxSON)
* Jung Huh -- [ICM-Week1-Blog](http://junghuh.com/itp-blog-intro-comp-media-1/), [JUNG](https://editor.p5js.org/jhuh3226/sketches/2Cpk2Gnyp)
* Rachel Wang -- [ICM Week-1 Blog](https://wp.nyu.edu/tischschoolofthearts-rachelyiranitpblog/2020/09/14/003icm-week-1/)
* Rebecca Melman -- [ICM WEEK 1 ](https://rebeccamelman1.wixsite.com/itpblog/post/week-1-1)
* Qiuyu Guo -- [ICM WEEK1](https://www.qiuyuu.com/post/icm-week1)
* Keunjung Bae -- [ICM Week01](https://editor.p5js.org/kjbae0101/sketches/cMnD691lS)/ [blog](http://www.keunjungbae.com/2020/09/15/icm-week01-self-portrait/)
* Sihan Zhang -- [ICM-Week1](https://editor.p5js.org/SihanZhang/sketches/JlWteJ-hN)


***

