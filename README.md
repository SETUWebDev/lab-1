# Lab Sheet 1: CSS Exercises

Hand in by committing and pushing every exercise to this repository, which already holds the starter files. Exercises 1 to 9 are from the original lab sheet. Exercises 10 to 12 are extension exercises on the cascade, browser defaults and inheritance, and @import.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 1** on the course site (Section 2).

> **To be completed Friday 25/9/2026.**
>
> **Comments (header and body) should be included in all files.**
>
> **Complete an AI Disclosure document for this lab sheet and commit it to this repository, with your lab tasks.**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: Heading styles (`E1.html`)
- [ ] Exercise 2: Paragraph classes (`E2.html`)
- [ ] Exercise 3: Headings and paragraphs (`E3.html`)
- [ ] Exercise 4: External style sheet (`E4.html`, `E4.css`)
- [ ] Exercise 5: SETU Carlow page (`E5.html`)
- [ ] Exercise 6: Box model (`E6.html`)
- [ ] Exercise 7: A class called center (`E7.html`)
- [ ] Exercise 8: Element-specific classes (`E8.html`)
- [ ] Exercise 9: Multiple classes (`E9.html`, `E9.css`)
- [ ] Extension 10: The cascade in practice (`E10.html`, `E10.css`)
- [ ] Extension 11: Defaults and inheritance (`E11.html`)
- [ ] Extension 12: Importing style sheets (`E12.html`, `E12.css`, `colours.css`, `boxes.css`)
- [ ] AI Disclosure document completed and committed

## Exercise 1: Heading styles

Using internal (global) style sheets, define your own styles for the h1, h2, ..., h6 tags, and create a document with six heading levels that use the newly defined header styles.

- [ ] Change the font sizes, font styles, text colour, background colour and so on.
- [ ] Use px, percentages and ems for font sizes.
- [ ] Try lots of different combinations to see the effects of all the different options.

![Just one example of the effects you could try.](brief/e1-sample.jpg)

**Commit as:** `E1.html`

## Exercise 2: Paragraph classes

Using internal style sheets, define three different paragraph class styles, para1, para2 and para3, that meet the following requirements, and create a document to see the effect of using these newly defined class styles. Note that the tag for a paragraph is `<p>`...`</p>`.

### para1

- Left and right margins of 20 pixels
- Padding of 16 pixels
- Background colour #e0f2fe (light sky blue)
- Text colour #075985 (deep blue)
- font-family of Arial, Helvetica, sans-serif
- font-size 22px
- font-weight normal
- Centred text
- Paragraph width 50% of the window
- A solid 6px border, colour #0284c7

### para2

- Left and right margins of 30 pixels
- Padding of 16 pixels
- Background colour #0f172a (near black)
- Text colour #fbbf24 (amber)
- font-family of Calibri, Helvetica, sans-serif
- font-size 32px
- font-weight bold
- Right-aligned text
- Paragraph width 50% of the window
- A dashed 4px border, colour #fbbf24

### para3

- Text indent of 40px
- Padding of 16 pixels
- Background colour #ecfdf5 (mint)
- Text colour #065f46 (deep green)
- Left-aligned text
- font-family of Georgia, "Times New Roman", serif
- font-size 20px
- Italic text
- Paragraph width 50% of the window
- A double 4px border, colour #10b981

![What the three classes look like.](brief/e2-sample.jpg)

**Commit as:** `E2.html`

## Exercise 3: Headings and paragraphs

Create six paragraphs, each with a heading. Use h1 through h6 for the headings. Then create a paragraph under each heading.

- [ ] The first and fourth paragraphs must use the para1 class.
- [ ] The second and fifth must use the para2 class.
- [ ] The third and sixth must use the para3 class.

Classes para1, para2 and para3 are from Exercise 2.

![What it should look like.](brief/e3-sample.jpg)

**Commit as:** `E3.html`

## Exercise 4: External style sheet

Move the internal style sheet from the previous exercise to an external style sheet file, and link the external style sheet file to your document. You should see the same result as the previous exercise.

- [ ] Cut everything between `<style>` and `</style>` and paste it into E4.css (without the `<style>` tags).
- [ ] Delete the empty `<style>` element.
- [ ] Add a `<link>` to E4.css inside the `<head>`.

```html
<link rel="stylesheet" href="E4.css">
```

**Commit as:** `E4.html`, `E4.css`

## Exercise 5: SETU Carlow page

Create a new .html file containing the following code. Add your comments to this code.

```html
<!DOCTYPE html>
<html>
<head>
  <title>About SETU Carlow Campus</title>
  <style>
    #text {
      width: 400px;
      background-color: #e0f2fe;
      height: 300px;
      overflow: auto;
    }

    .important {
      font-weight: bold;
      text-decoration: underline;
    }

    .picture {
      width: 400px;
      height: 300px;
    }
    footer { text-align: center; }
  </style>
</head>
<body>

<h1>SETU Carlow Campus</h1>

<img class="picture" src="setu-logo.jpeg">

<div id="text">
  <p>
  <span class="important">SETU Student Support Services</span>
  <p>SETU Student Support Services provides a range of supports that are focused on
  helping students both during the transition to third level and throughout their time in South East Technological University.
  The Student Support team works with students on a wide variety of issues, including personal and academic concerns.
  If the team can't provide you with assistance, they will certainly point you in the direction of someone who can. </p>
  </p>
  <p>
  <span class="important">SETU Carlow Campus Medical Centre</span>.
  SETU Carlow campus medical centre is nurse led and available to all full-time registered students and apprentices
  during college hours, throughout the academic year.
  ...
  <span class="important">Medical records are private and confidential and are not part of the main SETU records</span>
  </p>
</div>
  <p>
  <span class="important">Note</span> You must log in with your SETU Carlow email address (C00....@setu.ie) and your password.
  It may take a few hours after you register before you can proceed.
  </p>

  <footer>This info is taken from the SETU Website 2026 </footer>
</body>
</html>
```

The full Medical Centre text is in the online version of this exercise.

![When you run it in Chrome you should get this.](brief/e5-result.jpg)

**Commit as:** `E5.html`

## Exercise 6: Box model

> You can leave this exercise until we do the CSS box model in class.

Copy the previous exercise and save it as E6.html. Then make the changes necessary to create a webpage that looks like the following:

![Target page.](brief/e6-target.jpg)

- [ ] Add the appropriate margin, border and padding to the text div.
- [ ] Add the appropriate border to the image.
- [ ] Create a div for all of the page content and centre that in the middle of the page.
- [ ] Add the appropriate border and padding to that div.
- [ ] Ensure that whatever the padding and borders for the image and text, the width of the element will not exceed its stated width of 400px.

Ensure that all code is commented.

**Commit as:** `E6.html`

## Exercise 7: A class called center

Use the following code to style a class called center and note the effects:

```html
<!DOCTYPE html>
<html>
<head>
<style>
.center {
  text-align: center;
  color: #e11d48;
}
</style>
</head>
<body>

<h1 class="center">Red and center-aligned heading</h1>
<p class="center">Red and center-aligned paragraph.</p>

</body>
</html>
```

**Commit as:** `E7.html`

## Exercise 8: Element-specific classes

Change the code from the previous task to ensure that the styling is only applied to any h1 element that has a class name of center. Include a few more elements to highlight this.

```css
h1.center {
  text-align: center;
  color: #e11d48;
}
```

**Commit as:** `E8.html`

## Exercise 9: Multiple classes

Write the HTML and CSS to demonstrate targeting elements that have multiple classes, e.g. `<div class="blue box">` where blue and box are both separate style rules in the external style sheet.

Write the CSS rules for the following classes:

- [ ] A basic box: width, height and margins.
- [ ] A border: width, style and colour.
- [ ] Three different box colours: background and text colours, e.g. green, red, blue.

The HTML should have several divs using combinations of these classes, for example class="blue border box" or class="red box".

**Commit as:** `E9.html`, `E9.css`

## Extension 10: The cascade in practice

Extension, based on Chapter 6 (The cascade). E10.css sets h1 to blue. The `<style>` element sets h1 to red.

- [ ] Predict the colour of each heading, then open the page and check.
- [ ] Move the `<link>` so it comes after the `<style>` element. What colour are the headings now? Why?
- [ ] Give the second h1 an inline style that makes it purple.
- [ ] In a comment in E10.html, explain which rule wins in each case and why.

When two rules are equally specific, the one that comes last wins. Inline styles beat both.

**Commit as:** `E10.html`, `E10.css`

## Extension 11: Defaults and inheritance

Extension, based on Chapter 7 (Defaults & inheritance).

- [ ] Set a text colour and a font-family on body only, and see which elements inherit them.
- [ ] The link and the button do not change. Make them inherit with color: inherit and font: inherit.
- [ ] Remove the browser's default top margin on h1 and the default left indent on the list.
- [ ] Comment what each rule does, and which of your styles were inherited.

**Commit as:** `E11.html`

## Extension 12: Importing style sheets

Extension, based on Chapter 8 (Importing style sheets). Split your Exercise 9 styles into two files and bring them together with @import.

- [ ] colours.css holds .red, .green and .blue. boxes.css holds .box and .border.
- [ ] E12.html links one style sheet only: E12.css.
- [ ] In E12.css, @import colours.css and boxes.css.
- [ ] Add a rule above the @import lines and see what happens. Then move it below them.

```css
/* E12.css */
@import "colours.css";
@import "boxes.css";
```

@import rules must come before any other rules in the style sheet, and each must end with a semicolon.

**Commit as:** `E12.html`, `E12.css`, `colours.css`, `boxes.css`

## Handing it in: commit and push

There's no saving to a share drive. **Your work is handed in when you push it to this repository.** Whatever is here at the deadline is what gets marked.

1. **Accept the invitation** from GitHub (check your email) so you can push to this repository.
2. **Clone** it to your computer:
   - **VS Code:** *Source Control* → *Clone Repository* → paste this repository's address.
   - **GitHub Desktop:** *File* → *Clone repository*.
   - **Command line:** `git clone <this repository's address>`
3. Work in the cloned folder: edit the starter files that are already here (`E1.html`, `E2.html` …). Open them in **Chrome** to check them. The same exercises are on the course site, with live previews and automatic checks: copy your finished code back into these files.
4. **Commit** each time you finish an exercise, with a short message saying what you did, e.g. "Finish exercise 2". Little and often is best: your commit history shows how you built your work.
5. **Push** your commits to GitHub. Check on github.com that your latest work is there.

Commits pushed after the deadline aren't marked.

## Feedback

After marking, your mark and feedback appear in this repository as `FEEDBACK.md`.
