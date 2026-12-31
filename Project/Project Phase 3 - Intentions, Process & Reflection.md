---
title: Project Phase 3 - Intentions, Process & Reflection
date: 2026-12-31
tags:
  - final-project
  - reflection
publish: true
---

## Intentions

My project started with one question: what changes when a memory is told again? Each time we remember something, we rebuild it, and it changes a little. The telephone game shows this well, because the message at the end is never the same as the one at the start. I wanted to make a generative system that does something similar with my own memories. Each piece starts from one of my photographs, but the photograph itself is never shown. The code tells the memory again in its own way.

My main references were Zarina Hashmi and Mark Webster. Zarina's prints, for example _Home Is a Foreign Place_ (1999), show home and displacement with very little: a line, a grid or a single Urdu word. I tried to work with the same kind of restraint, so each piece has only a few colours and one scene. Mark Webster's _Neural Drawings_ (2023) made me think about how a personal trace can stay visible in a generative system. He passes his own hand-drawn marks through code, a neural network and printmaking. I liked the idea of passing a personal image through several steps in the same way.

I also used the Greek symbolon as a way to explain the project to myself. A symbolon was a token broken in two, and each person kept one half. In my project, the photo is one half. The other half is what only I remember about that moment, like the sound or the warmth.


## Process

During weeks 5 to 8 I mostly researched and brainstormed. I looked at Zarina's floor plans, borders and grids, read about Webster's process, and wrote down first ideas about home, memory and symbols.

Before the final direction I made two sketches in p5.js. The first was a poem animation: a short poem appears letter by letter, the wall underneath becomes less stable with each line, and old traces fade slowly. The second was a house module, a parameter study inspired by Zarina. The house is drawn as a cut line on paper with one gold accent. The mouse changes its height and the size of the opening, and every click leaves a pin-pricked copy behind. Both sketches were about a memory changing over time, and this is where the idea of retelling came from.

After that I made three quick tests. In the first, common words became symbols. In the second, a photo became ASCII art that you could disturb with the mouse. In the third, a memory was rebuilt out of pin-pricks. They all worked technically, but I didn't like how they looked. To me they looked more like diagrams than memories. I was also worried that my project would have an interesting concept but not look good, so I decided to look for a visual style first.

In coaching, we talked about passing content through several steps, from text to image to code, and about how each step reinterprets it. This made me think of the telephone game, where a message changes each time it's passed on, and that became the structure of my project, and an in class exercise from the module Prompt engineering

This gave the project a clearer structure. Soon after, I made _Cicadas_ (first called "Summer Evening"). It is a dusk scene made of text characters, with the sun, leaves that move and the sound of cicadas. It was the first test that felt like a real memory to me, so I used it as the model for the other two pieces.

I then made _First Snow_ and _Marigolds_ from two more of my own photos. In _First Snow_, a red car slowly disappears under the snow, and moving the mouse over it brushes the snow away. _Marigolds_ shows a garden with flowers and birds, in dark ink on light paper.

To keep the three pieces consistent, I gave myself four rules:

1. Each piece uses three colours taken from its photo. The code groups the pixels of the photo into main colours, and I choose three of them. The only change I made was in _First Snow_. The red there is the colour from the photo, but brighter, because in the photo the car is in deep shadow.
2. Each scene has one warm detail: the sun, the red car or the marigolds.
3. Everything is made of text characters.
4. Something is always moving, through light, wind, sound or the viewer.

Finally, I built a small gallery website (with the help of AI to generate quickly) with three views, Rooms, Wall and About, and published it on GitHub Pages. I also renamed two pieces. "Summer Evening" became _Cicadas_ and "Summer Afternoon" became _Marigolds_, because those names are closer to what I actually remember.

## How I used p5.js and how I tested

For the final project, I did it this way: 
First, AI looks at the photo and describes the scene as rules, for example where the tree, the fence, the path and the car are. It does not copy the pixels, so the description is already a small reinterpretation of the photo.

In p5.js, the canvas is divided into a grid of up to 96 × 96 cells. For every cell, the scene rules and `noise()` give a brightness value between 0 and 1. This value chooses a character from a ramp that goes from dark to bright: `.,:;~-=+*ox%#@`. A dark cell gets a dot and the brightest light gets an `@`. `text()` draws the character and `fill()` gives it one of the three colours.

`draw()` runs about 30 times per second. I use the time from `millis()` inside `noise()`, so the values change slowly and the leaves move and the snow falls. The mouse position also changes the values. The sound is made with the browser's Web Audio API and starts in `mousePressed()` after the first click.

Most of my testing was visual. I made small sketches in the p5.js web editor and asked myself whether they felt like a memory. Most of them didn't, and I dropped them. I also had technical problems at the start, because none of the code would run in the web editor. Some sketches needed a custom HTML file or used `preload()`, which was removed in p5.js 2.x, and some of my variable names, like `dot` and `alpha`, were already used by p5.js. After this I kept each test in one `sketch.js` file, loaded images with callbacks and renamed the variables.

Once the scenes worked, I compared them with the original photos and adjusted the grid size, the character ramp, the speed of the noise and the colours. Some details looked wrong and had to be fixed. For example, the snow on the trees first looked like flat stripes, so I changed it to layers that hang down. At the presentation, some classmates tried _First Snow_ themselves. I didn't test this in a structured way yet, but I want to do it next.

## Reflection
When I compare the pieces with the photos, some things stayed and some were lost. Some of the things were lost perhaps because I did not describe them in the rules. At first I saw this as a problem but later realised it fits the concept, because a retold memory also keeps some details and forgets others. 

I learnt that a good concept is not enough on its own: the tests I rejected had the right idea, but they did not look the way I wanted. The rules helped me more than adding new features. I also learnt that the rejected tests were useful, because they helped me understand what I was looking for. In a generative system, deciding what the code pays attention to and what it ignores is a big part of the design. 

AI wrote most of the code and described my photos as rules. I chose the memories and the photos, references and the rules, colours and sound. I think my role in the project can be seen closer to a director than a programmer. This was particularly useful since I did not have much prior knowledge in p5.js and allowed me to concentrate on the conceptual aspect of my project and to develop it further.  The AI's description of a photo is also kind of retelling, so it ended up being part of the concept as well. 

As next step, I could imagine building the project further for my own portfolio: each click would retell a scene again, a little further from the photo each time, until it becomes a different memory. I would also have a way for people to write how they read the scenes, what the scenes makes them feel/remember from their memories. 

I did test it orally with 2 friends ( I showed them my project and asked them what the images make them think about) what was interesting is they were able to give a mood, vibe to them and from that it made them remember a memory or moment. For instance with the *Cicadas* piece, it made one of them feel like its a warm afternoon outside, and reminded them of walking home after an event in summer.

Overall reflection after the module:
At the start of the module, I focused mostly on the final visual. I wanted something that looked aesthetic and cool. Throughout the lectures, however, I learnt to think more conceptually and to test a lot. The group discussions and the coaching also helped me brainstorm ideas and give my project a direction. I thought the artists and references we saw in class was quite enriching and inspiring. I also learnt new tools like the p5.js editor, which was fun to use. Journaling in Obsidian was more useful than I expected. It reminded me that the process is as important as the final result: we can learn a lot from it, and it helps us reflect on the next step.