## This Article is written based on Use Case
Our Use Case is that of ViCase, a DIY Case and Computer. For more information → [Real World Case Study](https://github.com/V-Squared/v2-Configurator/wiki/End-to-End-Examples)

## Motivation to build Powerful Navigation

**In short:** The new approach of the V²Configurator makes configuration of a DIY computer accessible to a much broader user base

**In detail:** If we build a configurator only for Professionals, we are limiting our customer base a lot. To open ViCase to Civilians (people who have no experience in putting together a DIY computer) we need to create a new breed of Configurator: Professionals come straight to the point to select the part they want. Civilians are taken by the hand, up to the point that all choices are made for them (with the Ready-Made Configurations). And when they want to change something, all information is available at their fingertip, provided by a clean and simple user interface.

Finally lets not forget, that ViCase is so innovative, that we sometimes turn Professionals into Civilians. By answering their questions right there and — then in the configurator — we avoid loosing Professionals with our technical specs that may sound to good to be true!



Overview
==========

## Traditional Configurators: One of three of bad choices!
I explored many configurators. They fall into one of three categories:

### 1) Only for specialists
These configurators are very organized and have a great logic to it that prohibits to make nonsensical choices. They are very minimalistic. Professionals love them. Professionals know what each part does and all they want to do is select the parts to make a system. These configurators work for them. But for everybody else there is not enough information to make a decision on a part and they give up. The time to find the information for each part is just adding up so that the total time needed to put together a system is more than Civilians want to spend. The Atelco configurator is a hero in this category.

### 2) Important but limited Choices
The Apple configurator is a hero of this category. Choices are boiled down to the really essential ones. Most people know what they are for. Dependencies are removed. This makes using this configurator easy enough for Civilians.

Apple solved the problem for themselves and for their customers.

Yet this is not a suitable solution for us, because Apple did not really solved the problem of managing the complexity of putting together a complete DIY computer. They very smartly avoided it.

### 3) Convoluted
Once in a while you find the third kind. These configurator try to put all information at your fingertips, but the user interface became so convoluted that it is not a pleasure to use.


## Our Target: New Choice: Have it all!
The ViCase configurator has a configurable user interface. This way the two type of users can adjust the Configurator to suit their individual needs:

### ViCase Configurator for Professionals
Pros do not need much information:

1. What choices are available
2. Comparison between choices

This is exactly what we present by default: The two sub-sections: "Your Choice" and "Comparison Table" are unfolded by default. Everything else is folded away.

### ViCase Configurator for Civilians
Civilians need more information. And we put them just one click away:

1. Your Choice (Radio Buttons with cost information)
2. Comparison Table (What is the difference between the choices)
3. Advice (When to buy which one)
4. Gallery (Lots of images)
5. Datasheet (content changes based on button pressed)
   - On our products we show data sheet inline
   - on 3rd party products we link to external data sheet
6. Interfaces (content changes based on button pressed)

There is more to it, please read on in the following chapters ...

How we do it all
============

## Remove all that is not needed
We only provide information that serves to make a decision on which part to buy. All other information — which sure would be nice to have — is placed in the Indiegogo campaign and later in the Product Pages.

## Strict and clear Structure
A clear structure is always good, but here it becomes a matter of survival. In order for the User to find a specific part, he needs to dig down three levels. If on every level there would be several options on where to find the part, his chances of finding are slim which would frustrate the user and make him leave our configurator. → So on every decision point it must be 100% clear where to drill down next to find what you are looking for.

## Configure the configurator
Every User is different in what interests him and what not. With our configurator she can unfold items of interest and fold away items of no interest. In essence the user is configuring the configurator to his preferences.

## Many ways of navigation
Good ways of navigation become very important, as there is so much content and it is mostly folded away. We committed a whole chapter to this topic in this Article → "Navigation Methods".

## Appealing Layout
A nice Layout goes a long way to accept a lot of information. Our Layout is based on two great templates: Bootstrap and Uber-Template for Joomla. We pay attention to color theme and leave enough white space.

## Lots of consistent visuals
A picture says more than a thousand words. Wherever we can work with visuals, we will do. To reduce complexity all visuals are made the same way (3D rendering) and are presented in the same style. Consistency is another great way to make lots of information acceptable.


## Clear Language

- **Levels:** Chapter (Group) → Section (Part) → Sub-Section (Parts Info)
- **Carts:** Village Cart, Third-Party Cart


Structure
=======

## Structure Overview
- **Chapter:** Top Level Division, e.g. ViCase and ViDock
- **Section:** Parts within a Chapter
- **Sub-Section:** Detail information for each part

## Top Level Navigation (Chapter)
- Folded Chapters double as visual ToC
   - Clicking the chapter title unfolds it, which brings you to its content
- 7 Chapter folded are short enough in height to fit on the screen
- Grouping by spacing and by color (see below)
- Background image in chapter title shows visually what is inside


## Grouping and color coding (Chapter)

1. **Ready-made Configurations:** {Alert Yellow: faf3d1}
2. **Us:** {Brand Light Teal: #039be5}
3. **Them:** {Them: #09ECFC}

## List of Chapters with grouping (Chapter)

- (1) Ready Made Configurations

------------------

- (2) ViCase: Tiny yet powerful and silent
- (2) ViDock: Modular PCIe Expansion

------------------

- (3) PC Parts & Accessories: Third Party
- (3) OS & Apps: Third Party


## Section (Parts)
- Chapters are divided into section
- As with every element in our Configurator, Sections can be folded
- Each Section is one Part. Example Parts of Chapter: ViCase Essentials
   - ViCase
   - ViCool-Silent
   - ViPico-Power
   - AC/DC Adapter

## About Sub Sections (Parts Info)
- Each Sub Section can be folded
- Each Sub Section gives specific information to the part 
- We will try to always have the same sub sections for all parts:
   1. Your Choice (Radio Buttons with cost information)
   2. Comparison Table (Concise specs side by side)
   3. Advice (When to use which one)
   4. Gallery (Similar to newegg)
   5. Datasheet (detailed specs, one product per spec sheet)
      - On our products we show data sheet inline
      - on 3rd party products we link to external data sheet
   6. Interfaces (Illustrations for each Interface)


Overview by Top Level Navigation
===========================

## Easing into the Configurator
Most configurators are scary as hell for Civilians. The top level navigation is designed with care to invite Civilians in. 

This is accomplish by:

- Reducing chapters to 7 only and by 
- Visually reducing the number to 3 only by color coding and grouping.
- Background images in Chapter Title show visually what is inside
- All chapters put together give user idea of all things he needs to do
- All visuals are carefully chosen to represent things a Civilian already knows
- Even though visuals are a collage, they are simplified by being line art

## Ready-made Configurations
- Yellow Attention Color invites to check out this one first
- 8 Use Case Category visuals

## Table of Content
When all chapters are folded the top level navigation doubles as Table of Content.





Navigation Methods
================
## Navigation by zooming out then back in
- Fold everything and you land on top level navigation (zooming out)
- Unfold the chapter of interest, Continue unfolding on each level and you reach your target

## Navigation by working top down
- We designed the Configurator in a strict top down order
- Open first top level, unfold one by one an work your way through top to bottom, then close this chapter and open the next one.
- When you reached the bottom you have completely configured your computer

## Navigation by Table of Content
We are thinking at a later to point to add a Table of Content

## Items in Cart (bread crumbs)
- Every part that you have configured is placed in the cart
- Each item in the cart is a link that brings you back directly to that part ...
- ... thus items in cart are breadcrumbs where you have been already

## Visual Tick Boxes
- Each part has a ghosted visual
- Once you configured the part, the visual is rendered in color ...
- ... thus you get tick box / bread crumb function:
    - all parts you still need to configure are rendered ghosted
    - all part already configured are rendered in color



Clearly separating Us versus Them
============================

## Consistent color code for Us and Them
- **Us:** Brand Highlight Color: Light Teal
- **Them:** Them Color

## Apply color code every where
- Top level border colors for each chapter
- Group chapters so that same colors are placed together

→ https://trello.com/c/c9vgJz3R/176-color-theme


# Reference
- [V²Trello►V²Configurator►Wiki►Navigation](https://trello.com/c/kzKckw0Q/116-v-configurator-wiki-navigation)