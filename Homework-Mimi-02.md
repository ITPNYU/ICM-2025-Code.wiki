## Week 7
### RESOURCES FROM CLASS
   * Bonus: Recursive functions to simulate nature.
      * [recursive count()](https://editor.p5js.org/icm4.0/sketches/0PgWklx7a)
      * [recursive tree](https://archive.p5js.org/examples/simulate-recursive-tree.html) | [Mondrian Version](https://editor.p5js.org/icm4.0/sketches/_aXG98IR1)
   - [Notes: The Internets](https://docs.google.com/document/d/17HwMnkeL5ONQcxdF7HNS0U6wNjFeswEJS_YD_wAmKAc/edit?usp=sharing)
   - [The DOM](https://github.com/ITPNYU/ICM-2023-Code/blob/master/weeks/07_dom.md)
   - [MDN Documentation](https://developer.mozilla.org/en-US/)
   - [p5 DOM functions](https://p5js.org/reference/#DOM)
   - [p5 Element reference](https://p5js.org/reference/#/p5.Element)

#### TEST YOURSELF
   * [DOM worksheet if you want to try.](https://docs.google.com/document/d/1LxNJ_uRwrff6-q4kGS-2Ryz7f2y7s5aO/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true) and also [continue to work on last week's worksheet](https://docs.google.com/document/d/12FGRlzYrDZG2-ePPF6QKuCDPoPFR_FlJ/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true).

#### ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

   Betty: After watching coding train 8.6 I tried to do the worksheet but after opening the devtools I can't even find which line is which   element of the NYT homepage so I gave up

#### Questions ([example questions](Example-Questions))

### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3 (~25 minutes)
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [p5VideoKit for Video Mixing Effects](https://github.com/jht1493/p5VideoKit)
   - [Full Resources](https://github.com/ITPNYU/ICM-2025-Media/blob/master/weeks/01_pixels.md)

***

# Week 6
* RESOURCES FROM CLASS
   * [All the versions of add()](https://editor.p5js.org/icm4.0/sketches/z55B4PoA9)
   * [Re-usable, encapsulated, portable, modular bounce()](https://editor.p5js.org/icm4.0/sketches/DfWY_lnn0)
   * [2 balls with numbered variables](https://editor.p5js.org/icm4.0/sketches/vASPriACf)
   * [10 balls with arrays](https://editor.p5js.org/icm4.0/sketches/IAj50QiRc)
   * [Ball() class](https://editor.p5js.org/icm4.0/sketches/1YoFHsR7U)
   * Bonus: Recursive functions to simulate nature.
      * [recursive count()](https://editor.p5js.org/icm4.0/sketches/0PgWklx7a)
      * [recursive tree](https://archive.p5js.org/examples/simulate-recursive-tree.html) | [Mondrian Version](https://editor.p5js.org/icm4.0/sketches/_aXG98IR1)

* TEST YOURSELF
   * [Worksheet](https://docs.google.com/document/d/12FGRlzYrDZG2-ePPF6QKuCDPoPFR_FlJ/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true)

* DO: EXPLAIN 1 THING. 
   * Prepare a 5-minute technical presentation of one of your sketches.
   * Focus on what's happening in your sketch computationally. Clarify the [vocabulary](https://github.com/ITPNYU/ICM-2023-Code/wiki/Vocabulary-List) you will use. Write out what you're going to say and prepare any diagrams that will help you explain what's going on. [See my demo video](https://drive.google.com/file/d/1AmhHdLk39jlOHPu3ZlvCUivD9soA58tx/view?usp=sharing) (It is much longer than the time you will have!)
      * Give yourself time to properly demo 1 aspect of your sketch. 
      * Explain 1 thing you learned in making your sketch.  Talk about what programming concept(s) you are using (e.g. objects and arrays, nested for loops, toggle logic, portable functions) 
      * Write down what you're going to say ahead of time. Prepare diagrams to help get your point across!
   * OPTIONS FOR WHAT TO DO:
      * Take this opportunity to really clean-up your code. You don’t even need to add any functionality!
         * Add descriptive comments.
         * Carefully name your variables and functions. 
         * Remove unnecessary repetition.
      * Mash up a couple of your past assignments into a new sketch.
      * Try incorporating arrays and classes with a sketch that has lots of something (balls, sheep, eyes).
      * IF you are already working with classes/objects and arrays:
         1. Re-organize / break-down your classes into the "smallest functional units" possible.
         1. Try different ways to have your objects "communicate" with each other in some way.

* READ / WATCH
   * [Videos 8.1-8.10](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)(~2 hours)
      * Focus on the basics, videos 8.1, 8.2, 8.4 (~30 minute)
   * [More resources from syllabus](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   * p5.dom section of Chapter 13.4-13.6 in Getting Started with P5.js

* Examples
   * [Video Examples](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/08)
   * [Getting Started with p5.js Chapters 13_05 + 13_06](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

* ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2023-Code/wiki/Example-Questions)
   * Lingwu - The tricky part of Task 8 is that a ball’s color depends on its relationship with other balls, unlike Task 6 where each cell reacts only to the mouse. If I store overlap as a property of each ball, it causes flickering, because each ball continuously compares itself with others in a nested loop. The color should toggle only when two balls just start overlapping or just separate, but with ball-level states, overlapping states of other pairs can cause a false detection, making it seem like a pair has separated when it actually hasn’t. I realized that I needed to record the overlap state between pairs of balls, which is to capture the intersubjectivity of each pair. I used a Map where each key is a pair of balls’ indices in the array, and the value records the overlapping state of that pair. It’s like a 2D array. This successfully solves the flickering problem.

 
* Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other
   * Betty -- [makeup!](https://editor.p5js.org/bettyz-mushroom/sketches/0t3nVIhGv) 
   * Michael -- [Presentation](https://editor.p5js.org/MichaelNadavNYU/sketches/WpNjg8aww)
   * Antonia -- [%%%](https://editor.p5js.org/ahz2032/sketches/7Kzzjfh_y)
   * Lingwu -- [presentation](https://www.notion.so/Midterm-Presentation-28d93d2e6df68032a194e0ca8e623274?source=copy_link) [task 6](https://editor.p5js.org/Lingwuli05/sketches/Yv9OhLAm1) [task 7](https://editor.p5js.org/Lingwuli05/sketches/ZaeOom9GX) [task 8](https://editor.p5js.org/Lingwuli05/sketches/Vj9v-zbL7)
   * Cathy -- [presentation](https://editor.p5js.org/cvd9683-gif/sketches/laNjPxOvW)
   * Brian B -- [presentation](https://www.notion.so/bjb2018/Recursive-Triangle-28ecc69c745e80aaa9b8eaad91ee01e8?source=copy_link)
   * Alyssa--[presentation blog](https://www.notion.so/midterm-28e137cd3718800484d8f513353a65f2?source=copy_link)
   * Kayla -- [presentation](https://editor.p5js.org/roxwav/sketches/xgmLrkkp5). 
   * Aditya De -- [presentation](https://docs.google.com/presentation/d/1H3CZiuv09X0zetz3BKfNA_p4CalC0h1gGjidjpT7O6g/edit?usp=sharing)
   * Liesl Ge -- https://www.notion.so/Midterm-28a49e601a1080468fe5c0ecb1fd80b1?source=copy_link





***
## Week 5
* RESOURCES FROM CLASS:
   * [Grid rollover](https://editor.p5js.org/icm4.0/sketches/oTGUxTTD3)
   * [Checkerboard](https://editor.p5js.org/icm4.0/sketches/9imymto9F)
   * [drawMyRect()](https://editor.p5js.org/icm4.0/sketches/cTOjtH_Ew)
   * [bounce()](https://editor.p5js.org/icm4.0/sketches/VIfP9L58w)

* REQUIRED ASSESSMENT ON LOOPS (1 of 2):
   * Location: Common Area outside of Room 426
   * There is no time-limit, however give yourself at least 30 minutes.
   * Topic: Loops. However it assumes basic knowledge of p5 drawing functions, variables and conditionals.    
   * Available windows of time:
      * Friday Oct 3 1-4PM
      * Monday Oct 6 3 - 6PM

* TEST YOURSELF
   - Complete the [Worksheet](https://docs.google.com/document/d/1RyNwS4MUZu2ll6Yx9QsCQrLzNNQcN8_n/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true)

* DO:  Functions are the basic unit of labor in your code. Take a sketch you’ve already done and re-organize the code into functional units of labor that you define. You can also conceive of an entirely new world of labor. What kinds of labor does it take to make your sketch run? 
   * Aim to keep `setup()` and `draw()` as clean as possible, and do everything (calculations, drawing, etc.) in functions that you define. 
   * Take care to name your functions precisely and accurately. Whenever possible, use verbs to name your functions. A good test of whether your functions are well-named is: Can someone else comment in/out individual function calls and predict what behaviors will start / stop working in your sketch?
   * Challenge goal: Write a re-usable function, a function you can call in multiple ways to do the same thing slightly differently each time.

* READ / WATCH
   - [Video 2.3 on JavaScript Object Literals](https://www.youtube.com/watch?v=-e5h4IGKZRY&t=148s) (~10m)
   - [Videos 6.1-6.3, 7.1-7.7](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/6-objects/1-intro)(~2h)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* Examples
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2021-Code/wiki/Example-Questions)
   * Lingwu: In this week’s worksheet, I ran into a problem in the last question. My original bounce() function looked like this:
   ```js
   function bounce(currentValue, speed, minValue, maxValue) {
      if (currentValue > maxValue || currentValue < minValue) speed *= -1;
   }
   ```
     I thought passing in different speeds (like xSpeed, ySpeed, or colorSpeed) would update them inside the function, but I found out this doesn’t work. I realized that the variables inside the function are local, and the values passed in are just copies, not references. So modifying them doesn’t affect the outside variables. I fixed this by adding a return value and reassigning it outside the function. I'm not sure whether this is the best approach.
   * Brian: why does my ball only gradually increase color after the second bounce ? [sketch](https://editor.p5js.org/bthedrop/sketches/k63ICyIzJ)
   * I wanted the wipe function on my sketch to wipe away the face and reveal the design with a for loop while the mouse is Pressed.  I have it revealing the face, but not design... 



#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other
   * Lingwu --[Blog](https://www.notion.so/Week-5-28293d2e6df680e382b7e11ffde54253?source=copy_link), [Haibara Ai, Altered Portrait](https://editor.p5js.org/Lingwuli05/sketches/z28rdZIHA)
   * Antonia -- [Sketch](https://editor.p5js.org/ahz2032/sketches/jMlVPSFJn)
   * Brian B -- [Sketch](https://editor.p5js.org/bthedrop/sketches/Yfj0lxrJ4)
   * Cathy D -- [Sketch](https://editor.p5js.org/cvd9683-gif/sketches/Zy1gAjNMT)
   * Alyssa--[Sketch](https://editor.p5js.org/alyssalij/sketches/-EDRHLB4p)
   * Betty--[apply lipstick](https://editor.p5js.org/bettyz-mushroom/sketches/ngRFjjwKn)
   * Liesl -- https://www.notion.so/Intro-to-Comp-Media-27449e601a1081048cbac1bcba864bf0?source=copy_link
   * Michael [Sketch](https://editor.p5js.org/MichaelNadavNYU/sketches/JaBvzlRIe)
   * Aditya -- [Labour](https://editor.p5js.org/ad7944/sketches/gudTb2Gxm), [Peer Pressure](https://editor.p5js.org/ad7944/sketches/zXeEWMm3W)
* Kayla -- [portrait](https://editor.p5js.org/roxwav/sketches/xgmLrkkp5)



***

## Week 4
* RESOURCES FROM CLASS:
   * [Toggle Light Switch](https://editor.p5js.org/icm4.0/sketches/JTsRXjktV)
   * [Hand-coded map()](https://editor.p5js.org/icm4.0/sketches/zl_Ibcc-I)
   * [Hand-coded Slider](https://editor.p5js.org/icm4.0/sketches/LKWpmfdnz)
   * [Basic Loop](https://editor.p5js.org/icm4.0/sketches/HgPOfua41)
   * [10-column Loop: Counting Pixels](https://editor.p5js.org/icm4.0/sketches/5Y8pb6KE1)
     
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1b6sCopAK7zXY4q_s3uhquHCyjg3eSzgf/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true)

* DO: Our ability to see patterns is what makes us human. However we also see patterns where none exist because our brains are biased towards detecting certain kinds of patterns over others (e.g. faces). Create a pattern by making something with a lot of repetition. Is the resulting pattern easy to see or hard to see? What would it mean to create the illusion of pattern? Can you predict what the pattern will be when you run your code or does it surprise you? You could take something you've already done where there was a lot of repetition in the code (e.g. your self-portrait) and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/5-functions/1-basics)(~40min) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
      * Name (optional): Question
      * How do i make it so that each column i hover over has a different color?
      * Why is my computer getting so slow?
      * Did we go over objects already?

Betty: For the pattern I made, I want to make the pupils in the eyes bounce just like the bouncing ball && I want to make the rotate works correctly

 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Lingwu --[Creative Task Blog](https://www.notion.so/Week-4-27993d2e6df680f78495dc3915c4c614?source=copy_link), [Portrait Spiral](https://editor.p5js.org/Lingwuli05/sketches/qrwRBlUyQ)
   * Antonia -- [Sketch](https://editor.p5js.org/ahz2032/sketches/x1EbXOGkP)
   * Aditya De - [New Grid, who this?](https://rococo-swan-aa71cf.netlify.app/), [Repetition and Movement](https://editor.p5js.org/ad7944/sketches/zXeEWMm3W)
   * Betty - [Blog](https://volcano-hamburger-626.notion.site/Week-4-2025-9-25-280e739d23aa8047b5acf31e9d4fc325?source=copy_link), [what r u looking at](https://editor.p5js.org/bettyz-mushroom/sketches/G43ftojuo)
   * Cathy - [Title of Blog Post](Link to Blog Post), [colorful scales](https://editor.p5js.org/cvd9683-gif/sketches/9jJEFqt-T)
   * Brian - [Blog](xyz), [pinwheel](https://editor.p5js.org/bthedrop/sketches/zNmzHRC-X)
   * Michael -[Blog](https://michaelnadav.wixstudio.com/michaelnadavitpblog/post/icm-week-04), [Sketch](https://editor.p5js.org/MichaelNadavNYU/sketches/kYTBlMDCC)
   * Alyssa-[blog](https://www.notion.so/Week-4-280137cd3718801a8d04e41b65f7f6dc?source=copy_link) [Blush Mist](https://editor.p5js.org/alyssalij/sketches/F_Lad6g-U)


***

# Week 3

* RESOURCES FROM CLASS:
   * [Dynamic line() drawing](https://editor.p5js.org/icm4.0/sketches/96HuBpQgN)
   * [width-2-height corners](https://editor.p5js.org/icm4.0/sketches/TOTkDN35r)
   * [Move line-rect towards mouse](https://editor.p5js.org/icm4.0/sketches/lFDDYWtnI)
   * [3 columns](https://editor.p5js.org/icm4.0/sketches/dwXop30AH)
   * [Bouncing Ball - Doesn't Work](https://editor.p5js.org/icm4.0/sketches/-n5HtqVlL)
   * [Bouncing Ball - Works](https://editor.p5js.org/icm4.0/sketches/NSAcBdhia)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1Bx2x_u6H7fo_TOi85ME4m40EtYzlsB1B/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true)

* DO: [Two roads diverged in a yellow wood, And sorry I could not travel both...](https://www.poetryfoundation.org/poems/44272/the-road-not-taken) Life is full of difficult choices, use conditional statements to control the flow of your programs. Create a sketch that asks people to make difficult choices that have surprising consequences. 
   - Which choices are easier, harder? Which choices are false choices?
   - What internal or external factors influence the choice? How do others’ choices affect your choices?
   - What choices surprise you with unexpected outcomes?
   - Can you combine choices to create hard-to-predict results? (Hint: Use && and ||) 
   - *Work in Pairs* Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors (if statement) and the other one codes the output behaviors (what to do if it’s true.) Can you swap sketches and riff off of your partner's work? Provide 1 sketch link per pair, however clearly describe who did what in the code.   

* READ / WATCH
   * [Videos 4.1-4.2](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/4-loops/1-while-for)(~25min) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Lingwu: I have an idea to share—it’s not exactly a question—but I feel that working with p5.js is quite different from the other programming languages I’ve learned. In most other languages I use, I usually declare variables inside functions so they remain local and are recreated each time the function runs. I also write my own main loop—often inside a main() function—to control when the program updates. In p5.js, things work differently. The draw() function is built-in and loops automatically about 60 times per second. Because of this continuous loop, any variable declared inside draw() would reset on every frame. So when I need to preserve state across frames, I have to place those variables outside draw() as global variables.
   - Betty: "if (millis() - time >= 500){rect(200,100,50,70)" I don't quite understand why == won't work. (I used > because I was testing) Also, why can't we write Q4 by using a 'for' statement? && can't figure out the 2nd challenge, 3rd challenge, and 5th challenge without map(). (Answer from Aditya) - use frameCount() instead of millis()
   - Antonia: I couldn't make mouseOver and map work on Brian and I's sketch. Also, how can you adjust speed of ++ variables when applied to called statements such as let x= y?
   - Brian: could you explain why this change works for W4 Q5     fillColor = ballX;
fillColor = map(fillColor, 0, 400, 0, 255); 
-> 
fillColor = map(ballX, 0, width, 0, 255); 



 
#### Homework Links: 1 Sketch Per Pair
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code) -- any other comments
* Kayla Shomar-Corbett & Betty Zhang -- [cats](https://editor.p5js.org/bettyz-mushroom/sketches/OpG3Xh9lf) [Betty Blog](https://volcano-hamburger-626.notion.site/Week-3-2025-9-18-279e739d23aa80cf8873fd7f42a7755c?source=copy_link)
* Brian Bishop & Antonia Zamorano -- [keep trying...](https://editor.p5js.org/bthedrop/sketches/M4pxIy9CA) || [Antonia's Blog](https://www.notion.so/Assignment-3-27aa09d3b6a980d1aa15e9c85e45d5b0?source=copy_link)
* Aditya De & Lingwu Li -- [Aditya Blog](https://rococo-swan-aa71cf.netlify.app/), [Chromatic Roads](https://editor.p5js.org/Lingwuli05/sketches/RKR4iDnvs)
* Alyssa Li & Michael Nadav -- [Blog](https://docs.google.com/document/d/1EAZ339Rds1Af_claGN2rUuU2zxH6hHVw9CVuTKEgfCc/edit?tab=t.0) [Sketch](https://editor.p5js.org/alyssalij/sketches/PzU0XjbNU)
* Cathy Doss & Liesel Ge-- [Blog](https://www.notion.so/Week-3-279fa643e37b805d88b4d544f264d890?source=copy_link) [Sketch](https://editor.p5js.org/cvd9683-gif/sketches/HXQEyXu3U)

***

# Week 2

* TEST YOURSELF: (Only use what we've learned so far: calling p5 functions and variables.)
[Worksheet](https://docs.google.com/document/d/125T0j9l_5vSwQZm0iKlD3xUegqNYSbcr/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true) Post a url to your answers on the Google Doc.

* DO: 
   * Consider the following cliches / pearls of wisdom: [No man is an island.](https://web.cs.dal.ca/~johnston/poetry/island.html) [There is no such thing as a new idea.](https://www.goodreads.com/quotes/843880-there-is-no-such-thing-as-a-new-idea-it) [Everything is related to everything else.](https://gisgeography.com/tobler-first-law-of-geography/) [It’s all relative.](https://www.amnh.org/exhibitions/einstein/time/its-all-relative) The world is defined through relationships and those relationships shape our perspectives. Use variables to build in some relationships between two or more elements in your sketch and think about how the perception of what’s happening is different depending on which element's perspective you take on. Think about:
      * What’s related to what?
      * How are they related? 
         * Is it a positive or negative relationship? [Example sketch.](https://editor.p5js.org/icm4.0/sketches/GmzxUn0VB)
         * Is it an amplifying or diminishing relationship? [Example sketch.](https://editor.p5js.org/icm4.0/sketches/1nRJqSAqK)
   * You should definitely take a mathematical approach to answering these questions but you can also take a figurative, metaphorical approach. 
   * The elements common to all of your sketches are: position, dimensions, stroke thickness, color values. Can you relate one or more of these elements to:
      * itself over time (so it changes over time)
      * a different element in your sketch
      * frameCount (which frame of animation is now)
      * mouseX or mouseY or the combined (mouseX, mouseY) mouse position
      * or something else!
   * You can revisit your self-portrait to build relationships (link the eyeballs together!) or create something new.

* WATCH, READ, RUN CODE:
   * Watch Conditionals [3.1 - 3.4](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/3-conditionals/1-conditionals) ~1hr
   * Getting Started with p5: Chapter 5 (Response). | [Chapter 5 Code](https://github.com/lmccart/gswp5.js-code)
   * Go further with Transformations (Optional)
      * [Transformations Video Tutorials](https://thecodingtrain.com/tracks/transformations-in-p5)
      * Getting Started with p5: Chapters 6 (Transformations) and 8.10-8.15 (More complex motion)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2021-Code/wiki/Example-Questions)
   - I’m curious—besides drawing visuals, what other kinds of things can p5.js be used for? -Lingwu
   - How can we effectively relate rotations to other aspects of our sketch? The math confuses me - Antonia


#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * Lingwu Li -- [Blog](https://www.notion.so/Week-2-26e93d2e6df680808254eb82666a76e5?source=copy_link) [Sketch](https://editor.p5js.org/Lingwuli05/sketches/g9UIY5fwz)
   * Aditya De [Blog](https://rococo-swan-aa71cf.netlify.app/), [Sketch](https://editor.p5js.org/ad7944/sketches/sCPQrJcjj)
   * Brian B -- [Blog](https://www.notion.so/bjb2018/Conditionals-271cc69c745e8097851ee0160c063210?source=copy_link), [Sketch](https://editor.p5js.org/bthedrop/full/ERrZc6ywS)
* Kayla Shomar-Corbett -- [intro to comp media - week 3] (https://www.tumblr.com/kscitp/794991632050225152/intro-to-comp-media-week-3?source=share)
* Alyssa Li--[Blog](https://www.notion.so/week2-272137cd3718808cb57bdcbe80d1931c?source=copy_link)[Sketch](https://editor.p5js.org/alyssalij/sketches/B1LBcQuRB)
* Cathy Doss-- [blog](https://www.notion.so/Week-2-272fa643e37b80f3b13fda3bbd524cca?source=copy_link), [sketch](https://editor.p5js.org/cvd9683-gif/sketches/3Kx817msE)
* Betty Zhang-- [Blog](https://volcano-hamburger-626.notion.site/Week-2-2025-9-11-272e739d23aa80a6936be42a604b3179?source=copy_link) [Sketch](https://editor.p5js.org/bettyz-mushroom/sketches/MhkxKHkTV)
* Michael Nadav-- [Sketch](https://editor.p5js.org/MichaelNadavNYU/sketches/qpN78-mtP)
* Antonia Zamorano -- [Sketch](https://editor.p5js.org/ahz2032/sketches/aPxG16JEl) || [Blog](https://www.notion.so/Assignment-2-27aa09d3b6a980ba8533cb0618b964ef?source=copy_link)


***

# Week 1
* RESOURCES FROM CLASS:
   - [p5 Editor](https://editor.p5js.org/) 
   - [p5 Reference](https://p5js.org/reference/)
   - [Order of Operations Example](https://editor.p5js.org/icm4.0/sketches/azqQs05hz)

* SET UP:
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1LfoHN70CDuqt8n7gfz-RnQX8VzuHfi-C/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create a "self" portrait using 2D primitive shapes. Play with symmetry in your portrait. Shapes include – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`.  Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's an example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
   - Write a blog post about how computation applies to *your* interests, **due 24 hours before the next class**.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2025-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - Follow the **TO THE LESSON** Link:
      - Watch *before* HW: [Videos 1.1 - 1.6](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/1-intro/1-intro)(~1h 15m)
      - Watch *after* HW: [Videos 2.1 - 2.3](https://thecodingtrain.com/tracks/code-programming-with-p5-js/code/2-variables/1-mouseX-mouseY)(~30m) 
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Name (optional) -- Question: Why is it that this is like this and that is like that?
   - How can we know the coordinations of each point quickly?
   - Cathy -- How to know where to put the control points on a bezier curve. It was hard for me to visualize where to put the control points and how that would affect the curve. 
   - What's the meaning of those empty () in coding?
   - How can we control a number of commands as a group?
                                                                                                                     
### Please make sure your posts are publicly accessible by testing them in an [Incognito (Chrome)](https://support.google.com/chrome/answer/95464?hl=en&co=GENIE.Platform%3DDesktop) or [Private Browser (Safari)](https://support.apple.com/guide/safari/browse-privately-ibrw1069/mac#:~:text=In%20the%20Safari%20app%20on,Browse%20as%20you%20normally%20would).

* Homework Links 
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other
   * Betty Zhang -- [Week 1 - 2025.9.4] https://www.notion.so/Intro-to-Comp-Media-Blog-263e739d23aa81f59e7ac602df826481?source=copy_link
                    [Betty-selfportrait] https://editor.p5js.org/bettyz-mushroom/sketches/ovtsyurDb
   * Antonia Zamorano -- [Blog](https://www.notion.so/Anto-s-ICM-blog-264a09d3b6a9808d95c4f1066d5e6627?source=copy_link) || [GitLink](https://github.com/ahz2032/icm)
   * Aditya De -- Why ICM? https://rococo-swan-aa71cf.netlify.app/ , Aditya Self Portrait https://editor.p5js.org/ad7944/sketches/_Aq95weqL
   * Cathy Doss -- Computation as connection https://www.notion.so/Week-1-267fa643e37b8035bb8cc6c62bc5ba03?source=copy_link , Cathy Doss-Week 1: Self Portrait : https://editor.p5js.org/cvd9683-gif/sketches/Zy1gAjNMT
   * Liesl Ge -- https://editor.p5js.org/Lieslge/sketches/RgWBU9T59
   * Brian Bishop -- [Coding Computation](https://www.notion.so/bjb2018/p5js-intro-26bcc69c745e80c2945adcff98e42ee5?source=copy_link), [Bald Brian Self Portrait](https://editor.p5js.org/bthedrop/sketches/ERrZc6ywS)
   * Alyssa Li --[ICM Blog](https://www.notion.so/ICM-Blog-26a137cd3718806bb840d27c45e87936?source=copy_link),[Sketch]
(https://editor.p5js.org/alyssalij/sketches/tnUn0zpyE)
   * Michael Nadav -- https://editor.p5js.org/MichaelNadavNYU/sketches/mKM4fEf8F, https://docs.google.com/document/d/1Ll4lsn2E_boAZhpdUgxJ6YTVI0oRmLB0_a7ekfIxXZI/edit?tab=t.0