# HTML & CSS Class from Nomad Coder

## What I need to do before taking lectures

### Download Google Chrome

### Download [Visual Studio Code](https://code.visualstudio.com)

### Download [GitHub Desktop](https://desktop.github.com)

## Composition of the Website

### What Makes a Website?

what's behind all the complicated interactivity or even the simplicity of a website?

**a website is just a set of text files**

the important thing is ...

nobody understands those text files.

Only browsers receive and understand those codes to build an understandable page.

### What is HTML?

A website is composed of two to three kinds of languages(texts), HTML, CSS, and JavaScript.

HTML(Hypertext Markup Language)

Browsers are stupid, which means they don't understand human language.

Thus it is required to explain to the browser for which sake the contents of the page are built, what is the title, what is the description, what is the sidebar, and so on.

### What is CSS?

CSS(Cascading Style Sheets)

CSS tells the browser what the contents look like.

### What is JavaScript?

JavaScript is the brain of a website creating its actual interactivity.

Of these three languages, HTML, CSS, and JavaScript, the only programming language is JavaScript, which programs the interaction between websites and clients in a front-end sense.

## HTML

It is very simple to code in HTML. What makes it easy is the purpose of the HTML, which is to tell the browser basically what is what.

`<HTML tag starts here> a content of the HTML tag </HTML tag finishes here>`

If we'd put the codes in the right place and remember the tags, the browser would show the contents in the expected form.

`h1>THE MOST IMPORTANT TITLE</h1>`

### Tag Attributes

Most tags require additional information to operate properly, which is called **Tag Attributes**.

`<a href="http://google.com">Go to google.com</a>`

### Rules of Structuring HTML Files

`<!DOCTYPE html> <!--this document is written in HTML-->`

`<html lang="en"> <head>invisible settings of the page</head> <body>contents that are visible for clients</body> </html>`

#### Head

Invisible settings for the website must be included in the head tag, whereas the body tag must consist of all the visible components of the website.

`<title>Home - My First Website</title>`

The title tag contains the title of the website, which can be found on the tab.

`<meta name="description" content="This is my website." />`

The meta tag has two different attributes, name and content.

`<meta charset="utf-8" />`

### Tags

#### Forms

Everything should be inside the form tag.

#### Semantic HTML

Non-semantic tags such as div do not give any meaning by themselves.

Developers would better use semantic tags to describe the document and contents clearly.

## CSS

, which is a style language.

Then how could we write CSS files?

`selector { property name: property value; }`

### Cascading Order

The reason why it's named "Cascading Style Sheet" is that it is read from top to bottom.

`h1 {color: yellowgreen; color: black; ... color: tomato}`

The h1 will be in tomato, because of the order of the cascading system.

### Boxes (Blocks and Inlines)

All the websites consist of BOXes and any sort of boxes, such as div, header, or main, doesn't allow anything to be located next to them.

These kinds of boxes are called "blocks", while different sorts of boxes that allow other contents next to them are "inlines", which means "in the same line".

Inlines don't have height and width as well as margin-top and margin-bottom.

If it is needed to give such property to inline contents, those must be changed into blocks.

Boxes have three properties, margin, border, and padding.

Margin is space outside the border of a box.

collapsing margin

When the border of a box is the same as that of another box, their margins become collapsed, which is called "collapsing margins" and it happens vertically only.

### Paddings and IDs

Padding is space inside the border of a box.

To differentiate multiple boxes collapsed by each other, IDs could be given to each of them, since the ID is a unique selector and one content may have only one ID.

### Classes

What if we want to apply the same style to multiple contents?

Here comes classes in CSS.

### inline-block

Contents that are "block" cannot be placed next to each other, while contents that are "inline" do not have any width or height.

Thus, if we want to create contents that have width and height as well as can be repeated in the same line, it can be solved by putting "inline-block" into the display.

But the inline-block property doesn't support the responsive web.

Here comes flex-box!

### Flexbox

Flexbox requires following the three rules below.

1. You do not modify the children but the parental content only.

2. Flex container (the parent) gets the "main axis" and the "cross axis". The default value of the former is horizontal, the latter vertical, which are, of course, able to be changed by flex-direction.

3. The order of a flex container can be defined in its "main axis" using justify-content and in its "cross axis" using align-items.

### Position

Using position doesn't aim at building actual layouts, but rather at modifying contents' positions in a smaller case.

#### position: fixed;

The position of content can be **fixed** on the specific location related to the browser.

#### position: relative;

"position: relative" modifies the position of content based on its initial location.

#### position: absolute;

Contents that have the absolute position receive their locational information regarding the closest "relative" parental content.

### Pseudo Selectors

Pseudo selectors are the way to point out specific elements in detail, other than the three kinds of using selectors below.

* just writing a tag name

* '.' + class name

* '#' + id name

`div:first-child {background-color: tomato;}`

`div:last-child {background-color: teal;}`

`span:nth-child(even) {background-color: skyblue;}`

`span:nth-child(3n + 1) {background-color: skyblue;}`

`div>span {text-decoration: underline;} /*choose direct children of div*/`

`p+span {text-decoration: underline;} /*choose one brother that is right next to p*/`

`p~span {text-decoration: underline;} /*can be used though the span is not right next to p*/`

`input:required {border: 1px solid tomato;}`

`input[type="password"] {background-color: teal;}`

`input[placeholder~="name"] /*inputs that contain "name" inside their placeholder attribute.*/`

`a[href$=".org"] {font-style: italic;} /*anchors that contain ".org" at the end of their href attribute*/`

### States

#### :active

When the content is being clicked.

#### :hover

When the pointer is over the content.

#### :focus

When the content is selected by keyboard controls.

#### :visited

When the anchor is already visited before.

#### :focus-within

When the container content has a child that is focused.

### Custom Property

You can save specific properties into variables called custom properties in CSS to minimize steps in editing the same codes.

`:root {--main-color: #efac34; --default-border: 1px solid var(--main-color);}`

`p {background-color: var(--main-color); color: white; border: var(--default-border);}`

### Transitions

Transition in CSS is how to change one state of the content to another, which is very useful if the content contains varied states regarding its pseudo selectors.

`/* ... */ transition: all 0.2s ease-in-out; /* ... */`

Transitions can be set with 3 values.

1. the content to apply the transition (all? background-color? border?)

2. the duration of the change

3. ease-in function or you can customize the function using cubic-bezier.

### Transformations

Transformation gives contents 3D movements, which doesn't affect any other container or neighboring contents.

The important thing is that transformations can collaborate with transitions.

`img {/* ... */ transition: transform 5s ease-in-out;}`

`img:hover {transform: rotateZ(90deg);}`

### Animations

To build some repetitive transformations, it'd be more effective to use animation frames.

`@keyframes coinFlip { from { transform: rotateX(0deg); } to { transform: rotateX(360deg); } } /*save the repetitive animation here*/`

`img { /* ... */ animation: coinFlip 5s ease-in-out infinite} /*you can make the animation be repeated infinitely if needed*/`

And you can also add more steps to the animation by percentage.

`@keyframes coinFlip { 0% { transfrom: translateX(0px); } 50% { transform: translateX(100px); } 100% { transform: translateX(0px); } }`

### Media Queries: Building Responsive Webs

Media queries help you to build contents that are responsive to the state of the screen your clients view.

`@media screen and (min-width: 600px) and (max-width: 700px) { div {background-color: teal;} }`

If it is required to change the CSS of the printed page, you can use "@media print {}".

`@media print { .navigator { background-color: none; } }`

## Git

### What is Git?

Codes are just texts, and texts are not easy to control.

Git helps you to track changes in codes, which means that using Git enables us to access multiple versions of a file.

Since Git sees files in binary format, it's possible to access all kinds of files using Git.

### GitHub

While Git is a version control system that keeps tracking our files, GitHub is where we actually upload those files.