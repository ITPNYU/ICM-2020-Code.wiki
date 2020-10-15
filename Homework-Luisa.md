## Contents
- [Homework Guidelines](#homework-assignments)
- [Getting Support](#support)
- Class Outlines and Assignments
  - [Week 1. Introduction and Drawing](#Week-1-Introduction-and-Drawing)
  - [Week 2. Animation: Variables](#Week-2-Animation-Variables)
  - [Week 3. Interaction: Conditionals](#Week-3-Interaction-Conditionals) 
  - [Week 4. Repetition: Loops](#Week-4-Repetition-Loops) 
  - [Week 5. Organization: Functions](#Week-5-Organization-Functions)
  - [Week 6. More Repetition: Objects and Arrays](#Week-6-More-Repetition-Objects-and-Arrays) 
  - [Week 7. The DOM](#Week-7-The-DOM) 

## Guidelines

A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

0. Practice by completing the weekly worksheet.
1. Do the assignment.
2. Contribute a question.
3. Post blog documentation: Ideally something visual, some written thoughts, and code. If you are struggling with your sketch and can't get things to work, put your energy into writing about what didn't work and what you did to try to solve it.

## How to Submit

Assignments are due the **day before** class each week. Tentative work is preferred over work that is turned in late. 

#### Weekly Worksheet

There are worksheets (linked below) to practice the concepts introduced in this course. You are expected to add links to your p5 sketches directly in these documents. Log in to your NYU account to access them.

#### Weekly Blog Post

To submit all other assignments (i.e. your blog posts or other documentation), use [this homework form](https://docs.google.com/forms/d/e/1FAIpQLSfAi0AsvP9uThlifLJ0a5lBd2IhLbi_l8HQVZl1uPmkY4cDAA/viewform?usp=sf_link).

Here is the spreadsheet with [everyone's responses](https://docs.google.com/spreadsheets/d/12rUbWnYGPtn-gRwx-u0wOmIDR_aboqfweA_t4uA2ZZY/edit#gid=1848555936).

## Support

If you find yourself struggling, there are many forms of support at ITP:

- Look out for the residents' [office hours](https://itp.nyu.edu/help/in-person-help/office-hours/) and help sessions.
- Visit [The Coding Lab](https://itp.nyu.edu/help/in-person-help/coding-lab/), a walk-up (and virtual) help desk for NYU students to get help with their code from ITP student mentors.
- Post a question in the [ITP Discourse](https://discourse.itp.io/) in the **icm category, tagged with our section icm002**. Think of Discourse as an asynchronous Q&A forum for peer support for solving technical issues and trouble-shooting, as well as for archiving discussions long-term. As more questions accumulate over time, it will become a useful technical support resource for everyone. Feel free to answer other students' questions, too! 
- Post a question in the **ITP/IMA Discord HELP-ITP #icm channel**. Think of Discord as chat. It’s a platform designed for synchronous connections and community messaging. If you need a question answered in real-time, consider posting here to chat with another student or resident who is currently online.
- [Need help asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

# Class Outlines and Assignments
## Week 1. Introduction and Drawing

* BEFORE CLASS:
  - Sign up for a [Github Account](http://github.com).  You need it to edit the inspiration projects wiki page.
  - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.
* CLASS OUTLINE:
  - Activity 1: Introductions. In a few minutes, [create a slide](https://docs.google.com/presentation/d/1giPlDrapwYSS75YhySyx04fk5kIsbJLB-_BOsmsgTC8/edit#slide=id.p) to introduce yourself
  - Discussion: What is computational media?
    * What is programming?
    * How can I apply programming to _____________?
    * As a ____________, why would I want or need to write software?
    * [Example projects for Inspiration](https://github.com/ITPNYU/ICM-2019-Code/wiki/Inspiration)
    * Can programming be an expressive medium?
    * Why are we introducing programming through drawing?
  - Intro to the p5.js editor, invoking functions, using parameters
  - Activity 2: Program a drawing. [Shared slides](https://docs.google.com/presentation/d/1hWmOljZ-BqJnsHmY6PbE_D-PFKblw5KRhnxlzfDKYuA/edit#slide=id.g940d8e7d2d_0_109)
* DO:
  - Test yourself: [Complete this worksheet](https://docs.google.com/document/d/1-DST8Dp1va-El2nG-LIcVRrJq1fU9i0nmID1NOCfwdM/edit?usp=sharing). Tip: for the red line, look up `line()` and `strokeWeight()`. You must be logged in with your NYU account to access the worksheet.
  - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
  - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2020-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  

* READ AND WATCH:
  - *Watch before homework:* [Videos 1.1 - 1.6](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~1h 15m) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) (~30m) 
    - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
  - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).
* ASK:
    * Post at least 1 question on [Discourse](https://discourse.itp.io/) tagged with our section _icm002_. Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

## Week 2. Animation: Variables
* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [Let vs var](https://www.youtube.com/watch?v=q8SHaDQdul0&feature=youtu.be)
   * [Code from class](https://editor.p5js.org/luisa/sketches/aI5S1keIm): place smiley at a random x position, then move it towards the right.
   * [Code from after class](https://editor.p5js.org/luisa/sketches/NnnP1DRTw): answer to the question "how to delay the start of an animation?"

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1bChCnXQwcddVfXHU03IXNyPCEhcXKKSGtBTJt6SJVE8/edit?usp=sharing). Post a url to your answers on the Google Doc.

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
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm002_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

## Week 3. Interaction: Conditionals
* RESOURCES FROM CLASS:
   
* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/18n_CI0Y9GVX_pFOtI3Auxe9pAnByQWh-UnlAW2uT2D8/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.
   * Tie the above two together and have an interface element control the visual design or behavior of other elements in your sketch.

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

## Week 4. Repetition: Loops
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/04_loops.md)
   * Code from class: 
       * [Map mouseX to background](https://editor.p5js.org/luisa/sketches/I6vWbaTKJ)
       * [Map mouseX to Hue](https://editor.p5js.org/luisa/sketches/swCqrrAbI)
       * [Use canvas as a 3D texture](https://editor.p5js.org/luisa/sketches/dNPB3eFtg)
       * [Random vs Noise - line and color](https://editor.p5js.org/luisa/sketches/GRqofX7Cs)
       * [While loop and for loop](https://editor.p5js.org/luisa/sketches/_O3Pv8V48)
       * [Nested for loop](https://editor.p5js.org/luisa/sketches/I1U7lmunu)

* FEEDBACK:
   - Please take a few minutes to complete [this feedback form](https://forms.gle/ChxnYWNCo1Ef5JP8A) - how is this class going so far? 

* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1Raqdm9yMFZF4nyRGxvM2FV4zfSCmmLf6cTU-YLGpa04/edit)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

## Week 5. Organization: Functions
* RESOURCES FROM CLASS
   - [Functions](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md)
   - Code: 
        - [Ring: draw shapes around a circle](https://editor.p5js.org/luisa/sketches/KL3Pijs1m)
        - [Rings function](https://editor.p5js.org/luisa/sketches/kRD2m057R)
        - [Exclamator](https://editor.p5js.org/luisa/sketches/d1WWxzG1X) - Challenge: modify the function so that it returns the text plus _n_ exclamation marks



* TEST YOURSELF
   - Complete the [Worksheet](https://docs.google.com/document/d/1oZClztGYg-H89fWgJXpt9HiZtZZQWmGHqaN4S-RE7Uw/edit#heading=h.gjdgxs)

* DO 
   - The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more): 
     - Reorganize "groups of variables" into objects. | [How to do this.](https://www.youtube.com/watch?v=-e5h4IGKZRY)
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design multiple times with different arguments.
     - If you are feeling ambitious, try embedding a function into an object.

* FEEDBACK:
   - If you haven't yet, please take a few minutes to complete [this feedback form](https://forms.gle/ChxnYWNCo1Ef5JP8A) - how is this class going so far? 

* READ / WATCH
   - [Videos 2.3, 6.1-6.3, 7.1-7.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~2h 15m)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* RUN CODE
   - [Week 4 Examples](https://github.com/ITPNYU/ICM-2020/blob/master/weeks/04_functions.md)
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
   - Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm002_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

## Week 6. More Repetition: Objects and Arrays
* RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/06_objects.md)

* TEST YOURSELF
   * Complete the [Worksheet](https://docs.google.com/document/d/1cyin4sIP00dgByEbRADMhDcCG6CVNYPOxdtaWBbLQzs/edit)

* DO: 
   * Next week you will be presenting your own assignments. Time limit is 5 minutes. Focus on what's happening in your sketch computationally. Write out what you're going to say and prepare any diagrams that will help you explain what's going on.
      * Give yourself time to properly demo your sketch. Show us what's interesting about the interaction.
      * What programming concepts are you using? (e.g. objects and arrays, nested for loops, toggle logic, re-usable functions)
      * De-construct for us 1 thing you think is interesting about how your sketch works.  
   * Design a sketch in an object-oriented fashion. Follow these steps and see how far you get (even just doing the first couple steps is ok!)
      1. Make one single object with just variables.
      1. Put one or more functions in the object.
      1. Try manually making two objects.
      1. Duplicate the object using an array and make as many as you like!
   * If you are already working with classes/objects and arrays:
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

## Week 7. The DOM
* RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   - For those interested in diving deeper into vectors and L-Systems, see Shiffman's book [The Nature of Code](https://natureofcode.com/)
   - [Move text around the screen](https://editor.p5js.org/luisa/sketches/-5eO1LZ-D)
   - [Save a frame](https://editor.p5js.org/luisa/sketches/cHa7Q3OHU) (on Duncan's sketch)



* TEST YOURSELF
   * [Complete worksheet](https://docs.google.com/document/d/1oHVK_6tyWezpsxgXE-emMD68_TVzlg4tQktCURu5dCs/edit)

* ASK
   * Post at least 1 question on [Discourse](https://discourse.itp.io/c/icm/5/) with the tag _icm002_ Please feel free to answer each other's questions. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

* READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/01_pixels.md)

