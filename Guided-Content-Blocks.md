# Guided Content Block Set

Owner: Michael Piccorossi

Guided Content Block Set

## Overview

The Guided Content Block Set was created by Alley Interactive in the Fall of 2023 based on specifications and use case defined by Michael Piccorossi. It was initially created to support the release of the [How History Has Shaped Racial and Ethnic Health Disparities](https://www.kff.org/how-history-has-shaped-racial-and-ethnic-health-disparities-a-timeline-of-policies-and-events/) feature, but was  designed and engineered to support use for future editorial products with a similar structure.  

## Purpose

The purpose of the Guided Block set is to enable a digital producer to create an editorial product that includes “Sections” and “Entries” with a navigation menu that is  automatically generated based on the contents of each Entry. 

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled.png)

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%201.png)

## Guided Content Template

Currently, the Guided Content blocks require using the Guided Content template in order to display the proper styles.

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%202.png)

## Using the Guided Content Blocks

To use the Guided Content block, select “Guided Content” from the block menu 

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%203.png)

## Guided Content Block Elements

- The guided content blocks contain **Sections** and **Entries**
    - **Entries** can include any combination of other blocks
- The sticky nav menu is auto generated based on the contents of the Sections

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%204.png)

### **Section Headings**

- These also populate the top level menu labels
- They render as h2

### **Entry Headings**

- These also populate the submenus
- They render as h3
    - When you want the menu label to be shorter than the actual heading - you can use “short label field” in the block editor to designate a short label - see examples below

### **Entry eyebrow (optional)**

- Renders above the Entry Heading
- Entries can be categorized into groups, by designating **Entry Labels** which are defined at the top level of the block
    - **Entry Labels** can be assigned a color (optional)
    
    ![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%205.png)
    

### Example

- Back-End

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%206.png)

- Front-End

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%207.png)

## Entry Share Links

Each entry has a share-link icon that deep-links to the specific section of the page, and pulls in the first-image from the entry as og:image and the 

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%208.png)

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%209.png)

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%2010.png)

## Mobile Rendering

The mobile view is currently configured so that the **Guided Content Sections** appear as horizotal buttons that scroll off the screen - ideally with the last button in the viewport intentionally cut-off so that the user knows there are more buttons to the right.  

**NOTE:**  We consciously made the decision to NOT show the individual **Entry** buttons in the mobile view because it complicated the UX. (We explored a couple options to include the **Entry** buttons, but couldn’t come up with a satisfactory solution, and opted to assume that people would scroll)

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%2011.png)

## Enhancements we need to discuss with 10up

### Guided Content Template

Currently content placed at **the top** of the Guided Content template is constrained at a max-width of 820px.  This was fine for the first project, but we need the flexibility to go full-width. Then we can use the column block to control the right and left margins if we want to replicate the current layout.   

![Untitled](Guided%20Content%20Block%20Set%20488c77c6c549453fbc0a3ec7fdf8722a/Untitled%2012.png)

### Mobile Navigation

We have several near-term projects where we want to use the Guided Content blocks, but they only have one-level of content (vs. the first project which had two) - basically a single section with eight to ten entries.  We want to maintain the sticky nav for the Entries, but on mobile, we want those entries to become the elements the take on the horizontal-nav scrolling.  Not sure how to do this, but I can explain further and discuss.  

### SEO:  Canonicalization of deep links

See separate attachment with contents of Alley Jira ticket