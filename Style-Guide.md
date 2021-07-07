# Introduction

The purpose of this style guide is to set standards for how the Quarto.org docs revision should be written. This guide will cover *heavily suggested* sections, tone, target audience, formatting, and other things. The Quarto docs will be written using the [Diataxis](https://diataxis.fr/) model that separates documentation into four distinct modes: tutorial, how-to guides, explanations, and reference. We'll begin with some concepts that are universal to each section.

## Tone

Conversational. Chill. Eager to thrill.

## Formatting

File names, file extensions, variables, and names of programs and languages should always be formatted as inline code. For example: 

   A `qmd` file can contain `Python` or `R` code; Quarto will determine which kernel to run when you enter `quarto command`.


### Code chunks

If the narrative calls for modifying a file, the first line of the code chunk should be a comment with the name of the file being modified. For example:

```
# sample_python.py
xs = [x for x in range(10)]
```

This is not always possible, however. For example, JSON has no comments. In such cases, put the title of the file being modified in inline code above the chunk. For example

`/etc/rstudio/rstudio-prefs.json`
```
{
  "show_user_home_page": "always"
}
```

## Tutorial

(Diataxis: [Tutorials](https://diataxis.fr/tutorials/))

This is where someone who has zero knowledge about Quarto will start. The aim of the tutorial is to teach the reader just enough for them to get started rendering Quarto documents on their own and to spark an interest in learning more. The current end goal of the tutorial section is to teach the user how to `quarto serve` and iterate on a simple multi-document project. The scope may change later. 

I'm guessing this should take about 1-2 hours, though the tutorial will be broken up into several chunks so that each section doesn't take more than 10-15 minutes. This is so the reader feels like they're making progress and gives natural breaking points.

### Target audience

The Quarto tutorial is written for someone who has just heard about Quarto, has some basic experience with using R or Python, and wants to learn how to render their documents nicely.

### Sections



## How-To Guides

(Diataxis: [How-To Guides](https://diataxis.fr/how-to-guides/))

I'm expecting these to be about an hour in length or so.

### Target audience

### Sections

Every guide should begin with an Introduction section that, at minimum, tells the reader what they will be learning, what minimum knowledge is required, and any links to data or example files right up front. Additionally, every guide should end with a "Next Steps" section that links the reader to other guides on the Quarto website, off-site resources that offer background knowledge on the subject covered, project ideas, or anything else that the author thinks is relevant. Besides these sections, the remaining structure of the How-To Guide is up to the author.

## Explanations

(Diataxis: [Explanation](https://diataxis.fr/explanation/))

## Reference

(Diataxis: [Reference](https://diataxis.fr/reference/))

