# Colour Search Laboratory

Does knowing where to look make a hidden character easier to see? Can you tell something is there before you can read it?

The Colour Search Laboratory explores these questions using a rectangular field of coloured dots. Each trial hides one or two digits or letters at a random location, or leaves the field without a hidden target.

## How to access

The tool is contained within a single HTML. It can be downloaded and run in in a browser offline without installation or can be accessed via GitHub Pages here: https://pierswalker71.github.io/Colour_search_lab/colour_search.html 

## Exploring levels of visual discrimination

The tool explores three levels of visual discrimination:

- **Detection** – Determining whether something is present.
- **Recognition** – Distinguishing its general characteristics, in this case whether one or two characters are present.
- **Identification** – Determining exactly which characters are present.

These are collectively referred to as Detection, Recognition and Identification (DRI).

## How to use the tool

The main control is **Colour separation**, which adjusts the colour difference between the target and background dots. Increasing the separation makes the target easier to distinguish. People with colour vision deficiency may find that values above 100% are needed for some colour combinations.

Explore whether different colour separation thresholds are required to detect, recognise and identify the characters. Use fresh trials at each setting to keep the location, content and presence of the target unpredictable.

Once you have established your approximate thresholds, experiment with the other controls:

- **Luminance noise** – Varies the brightness of individual dots.
- **Target brightness contrast** – Adjusts the brightness difference between the target and background.
- **Starting colour** – Changes the underlying colour palette.

The **Colour pair type** parameter can be used to test colour combinations associated with different types of colour vision deficiency.

You can also explore how target size, boundary strictness and dot size influence visual discrimination.

## Repeatability

To repeat a trial or share the same sequence of trials with someone else, copy the setup code under **Trial settings**.

## Advisory

This is an exploratory tool and should not be used for the clinical diagnosis of colour vision deficiency.

## Colour model

The palette calculations draw on [Machado, Oliveira and Fernandes (2009)](https://doi.org/10.1109/TVCG.2009.113).
