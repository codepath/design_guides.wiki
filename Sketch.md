###Goal:
The goal of this week is learning how to use Sketch as a layout tool for showing different screens and states.

###Outcomes:
  - Understand Interface
  - Be able to create basic UI Elements
  - Understand Basic Color controls, Grid, Artboards
  - Create Multiple Screens
  - Export
  - How to present user flow

###Before the class:

- Install the Sketch.app trial (Link: https://www.sketchapp.com/)
- Install Plugins 
  - SketchToolbox(http://sketchtoolbox.com)
  - Craft from Invision (https://www.invisionapp.com/craft)
  - Nudg.it (Link: http://nudg.it/)
  - Sketch Runner (Link:http://sketchrunner.com/)
  - Scala Color( https://bjango.com/mac/skalacolor/)
- Read through the below topics as well as **Meng To's [Quick Intro To Sketch](https://designcode.io/sketch)** 

## What is Sketch?
### Professional digital design for the Mac.

- Primarily, a UI design tool
- Mac only

### Pro:

- Lightweight:  It barely hits 41MB in disk space, compared to Photoshop's 1.6GB.
- Supports raster and vector, regardless it is based on pixel or points
- Designed for UI Design
  - Grids, Layouts, Symbols, Styles.
  - Easy to export (supports 1x, 2x, SVG, etc.)

### Con:

- Not for pure raster (can edit photos, but not well)
- Only for Mac
- Pen tool is limited, illustration or icon is easier to be done in Adobe Illustrator 🎨

## Introduction:
### 1. Environment

<img src="https://cloud.githubusercontent.com/assets/4413445/15921604/64515b02-2dd7-11e6-9b93-6cc0a6b09993.png" width="720">
- Toolbar- common controls for the interface
- Navigator - allows you to navigate between pages and control layers
- Inspector- provides controls for the selected object.

![edit_tool_bar](https://cloud.githubusercontent.com/assets/4413445/16030416/92d7dc4a-31a5-11e6-9c16-a7d0c1c42e1d.gif)

###2. Element:

- Page: A group of artboards, can use to save different versions, such as when you create one app, you have 3 pages: iOS, Android and assets
- Artboard: Each artboard is a screen of your app
- Layer: Each layer is stored an object. 

![artboard_page](https://cloud.githubusercontent.com/assets/4413445/16030469/20a97a24-31a6-11e6-9322-a7a251170778.png)

###3. Objects:

Objects are used to build a mockup. You can use a combination of elements to create a composition- most of the common ones can be found in the toolbar. 

- Shape: Such as banner, button, navigation bar
- Text
- Image

## Walkthrough:



### 1. Create a new file
 (Learn more about workspace:  https://www.youtube.com/watch?v=fndq5vWZTy8&index=2&list=PLLnpHn493BHE6UIsdKYlS5zu-ZYvx22CS)

###2. Using Plugin
Sketch Runner: Command + ’ (single quote)

Sketch Runner (https://vimeo.com/163330657) is a plugin that allows for quick keyboard commands- similar to Alfred or Spotlight for OS X. If you are having trouble finding a command or configuration, most of them are available in the Sketch Runner Input box.

###3. Set Up

- Create a new file: Command+N
- Create a new Artboard: A
- Make grid

  - Plugins > Sketch Runner > Grid Setting 
  - Control+G to show/hide grid

![makegrid](https://cloud.githubusercontent.com/assets/4413445/16031027/c486a996-31ab-11e6-878d-ff0f3a90415e.gif)

4. Status bar 
Copy from a template - Sketch includes many basic UI templates (iOS apps, for example) that allow you to copy and paste basic buttons and widgets into your document. 

<img width="500" alt="template" src="https://cloud.githubusercontent.com/assets/4413445/16031105/8e9b2144-31ac-11e6-94e1-fc9eb0d7d5f9.png">

5. Banner
- Create Shape or **R**

<img width="500" alt="shape" src="https://cloud.githubusercontent.com/assets/4413445/16031133/bde23398-31ac-11e6-9994-bf30c88b524f.png">

- Apply Color 

![appcolor](https://cloud.githubusercontent.com/assets/4413445/16031269/17f0adaa-31ae-11e6-929e-d9a6c5da40fe.gif)

Add Text ('Insert' Toolbar Button or **T** )

<img width="497" alt="text" src="https://cloud.githubusercontent.com/assets/4413445/16031280/41797d82-31ae-11e6-9f0d-d7028f696acf.png">

### 6. list
- Create Shape

![createshape](https://cloud.githubusercontent.com/assets/4413445/16031329/cabca344-31ae-11e6-965d-7fbb90b73cca.gif)
- Group Object: Cmd + **G**

![groupobject](https://cloud.githubusercontent.com/assets/4413445/16031396/74d8eefa-31af-11e6-8b63-d627ad8dd93d.gif)
- Duplicate Object: Opt + Drag


### 7. Nav

- Create Shape
- Create Text
- Align Object

![alignelement](https://cloud.githubusercontent.com/assets/4413445/16031442/02542af6-31b0-11e6-90f3-cf01666b94af.gif)
- Place Image with Craft

![craft_placeimage](https://cloud.githubusercontent.com/assets/4413445/16031464/55797f38-31b0-11e6-9d88-47d4a18e5fd4.gif)


## Extras

### 8. Using Masks
- Mask with Shape
- Alpha Masks
![masks 2x](https://cloud.githubusercontent.com/assets/4413445/16173042/3f6e52d4-354a-11e6-90ba-b2a0ff56c0b6.png)
[Sketch Mask](https://www.sketchapp.com/learn/documentation/04-shapes/4-masking.html)

### 9. Measure & Specs

Sketch is very helpful in measuring objects for implementation. 
- Sketch Measure

![687474703a2f2f75746f6d2e64657369676e2f6d6561737572652f3235362e706e67](https://cloud.githubusercontent.com/assets/4413445/16173052/601a4a10-354a-11e6-9f16-320a9b6e95ac.png)

[Sketch Measure](https://github.com/utom/sketch-measure)

- Zeplin is an app that allows you to upload sketch files to a separate private repo to share with your team. Also allows for quick and easy inspection of elements.

<img src="https://cloud.githubusercontent.com/assets/4413445/16173090/1f994fc6-354b-11e6-9ca8-6936b7c3bcf8.png" width="400">

[Zeplin](https://zeplin.io/)

### 10. Mirror
![sketch-mirror-01](https://cloud.githubusercontent.com/assets/4413445/16172987/20d8a096-3549-11e6-91b5-ee3a74936176.png)
[Sketch Mirror](https://www.sketchapp.com/learn/documentation/14-mirror/1-mirror.html)

### 11. Symbol
Create Symbol
![create symbol](https://cloud.githubusercontent.com/assets/4413445/16645118/890ce30c-43d6-11e6-8765-fc3d0433db43.gif)

Insert Symbol
![insert symbol](https://cloud.githubusercontent.com/assets/4413445/16645324/f705c0ee-43d7-11e6-9e37-28f2e4476b2e.gif)

Edit Item from Symbol
![edit symbol](https://cloud.githubusercontent.com/assets/4413445/16645326/fc0197bc-43d7-11e6-96f7-493ffac8221a.gif)

### 12. Export
![export](https://cloud.githubusercontent.com/assets/4413445/16645147/c8cfbc58-43d6-11e6-9ce3-bcae69539474.gif)


