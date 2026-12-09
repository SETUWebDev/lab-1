# Lab Sheet 1: Introduction to CSS

A short lab: four exercises that test Section 2 (style rules, classes, the three ways to add CSS, the cascade and inheritance), and an extension that gives your own Introduce yourself site its first style sheet.

Hand in by committing and pushing every exercise to this repository, which already holds the starter files.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 1** on the course site (Section 2).

> **Due date to be confirmed.**
>
> **Comments (header and body) should be included in all files.**
>
> **Complete an AI Disclosure document for this lab sheet and commit it to this repository, with your lab tasks.**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: Your first style rules (`E1.html`)
- [ ] Exercise 2: Classes (`E2.html`)
- [ ] Exercise 3: An external style sheet (`E3.html`, `E3.css`)
- [ ] Exercise 4: The cascade and inheritance (`E4.html`, `E4.css`)
- [ ] Extension 5: A style sheet for your own site (the `E5` folder)
- [ ] AI Disclosure document completed and committed

## Exercise 1: Your first style rules

E1.html is a page about the Computing Society. It has no styles yet. Add an internal style sheet (a style element in the head) with these rules.

- [ ] body: font-family Arial, Helvetica, sans-serif, and text colour #1f2937.
- [ ] h1: colour #0e7490, font-size 2.5rem, centred.
- [ ] h2: colour #7c3aed and a 2px solid #7c3aed bottom border (border-bottom).
- [ ] p: font-size 18px and line-height 1.6.

**Commit as:** `E1.html`

## Exercise 2: Classes

E2.html is a noticeboard with three paragraphs. Style them with classes in the internal style sheet.

- [ ] A class .notice: background colour #e0f2fe, 12px of padding and a 6px solid #0284c7 left border (border-left). Give the first two paragraphs class="notice".
- [ ] A class .urgent: text colour #b91c1c and bold. Give the second paragraph both classes: class="notice urgent".
- [ ] An element-specific class p.small: font-size 14px. Give the last paragraph class="small".

**Commit as:** `E2.html`

## Exercise 3: An external style sheet

E3.html is a timetable page styled two ways at once: an internal style sheet and inline style attributes. Move all of it into E3.css.

- [ ] Move every rule from the style element into E3.css, then delete the style element.
- [ ] Turn each inline style attribute into a rule in E3.css (use a class for the highlighted day), then delete the style attributes.
- [ ] Link E3.css from the head with a link element.
- [ ] The page should look exactly the same as before. Add a header comment to E3.css.

**Commit as:** `E3.html`, `E3.css`

## Exercise 4: The cascade and inheritance

E4.html and E4.css make a small menu page, but some rules fight each other and some repeat what inheritance already does.

- [ ] Two rules give the h2 a colour. Work out which one wins and why, and write the answer in a CSS comment. Then make the h2 green (#15803d) by changing the order of the rules, not by adding !important.
- [ ] The font is set on body, and again on p and li. Delete the font-family from p and li so they inherit it from body.
- [ ] Remove the browser's default 8px margin around the page: body margin 0.
- [ ] Remove the bullets and the default left padding from the nav list: list-style none and padding-left 0.

**Commit as:** `E4.html`, `E4.css`

## Extension 5: A style sheet for your own site

Copy your Introduce yourself site into the E5 folder of this repository, then give it its first style sheet.

- [ ] Create style.css and link it from every page. No style elements and no style attributes.
- [ ] Set the font, text colour and background once, on body, and let the other elements inherit them.
- [ ] Style your headings, links and lists, and add at least one class that you use on more than one page.
- [ ] Split your CSS into two files, colours.css and layout.css, and @import them at the top of style.css.
- [ ] Comment each style sheet, and validate it at jigsaw.w3.org/css-validator.

**Commit in:** the `E5` folder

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
