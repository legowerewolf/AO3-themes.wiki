# Introduction

When creating any content, it's important to make it accessible. When writing, you need to recognize that reading isn't the only way people will consume your media. Some people, whether out of biological necessity or a desire to multitask, will use screen readers to listen to your story. In those cases, it's important to make sure the screen reader understands when the text has more meaning than raw words convey. 

# Existing Standards and Guidelines

As of the date of the last revision, the main web standard for content accessibility is the [Web Content Accessibility Guidelines](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines), created by the [World Wide Web Consortium (W3C)](https://en.wikipedia.org/wiki/World_Wide_Web_Consortium). The parts of the guideline that applies to the content *you* create are:

* 1.1: Provide text alternatives for any non-text content so that it can be changed into other forms people need, such as large print, braille, speech, symbols or simpler language. _(Non-text content includes the aforementioned additional meaning.)_
* 3.1: Make text content readable and understandable.
* 4.1: Maximize compatibility with current and future user agents, including assistive technologies.

# How to Use Semantics to Add Meaning

You're probably thinking "Uhh, that's a bunch of scary words. How do I actually, y'know, do that?" The answer is _semantic markup_. When you write digital texts, you use markup to tell the device how to display your content to your reader. Semantic markup takes that a step further to provide meaning for the user _and_ their device.

The markup language for the Web is called HTML, the HyperText Markup Language. In the current version, HTML5, there are hundreds of different elements you can use. We're going to focus on the basics here; you're writing a story, not building a full website.

HTML elements are (usually) comprised of an opening tag, content, and a closing tag. 
* The opening tag declares what type of element this is and its attributes. You mostly don't need to worry about attributes. 
* The content is, well, the content. It's what you want the reader to see.
* The closing tag is very simple. It's sort of like the punctuation on a sentence.

Tags are wrapped in angle brackets `< >`. The closing tag has a slash `/` after the opening bracket, like this: `</ >`.

The subset of HTML5 described below is based on what Archive of Our Own allows. 

## Block-level semantics
These elements define blocks of text, like paragraphs, sections, lists, and blockquotes. 

### Paragraphs
AO3 Markup: `<p> ... content ... </p>`

Instead of separating your paragraphs with a new line or two, you wrap them in the paragraph tags. Paragraphs should contain only text. 

### Content divisions
AO3 Markup: `<div class="_"> ... content ... </div>

Content divisions are mainly used to wrap other elements to enable work styles to control how they display. For example, the texting part of the work skins provided here is powered by `<div>`s.

AO3 will interfere with any content divisions without a `class` attribute, so for a meaningless content division we just provide an underscore as a meaningless class name.

## Text-level semantics
These elements add additional meaning to the text they contain. Use them when you would, for example, bold or italicise _to provide emphasis_, not when you wish to express non-verbal forms of communication such as messaging or telepathy. 

| Meaning | Tag | Rendered | Explanation |
| ---     | --- | ---         | --- |
| Stressed emphasis | `<em>stress</em>` | <em>stress</em> | Use this when you want to emphasize a word or words. |
| Strong importance | `<strong>important!</strong>` | <strong>important!</strong>| Use this when you want to mark a word or words as important. Not as useful for prose. |
| Quote | `<q>Hello,</q> he said.` | <q>Hello,</q> he said. | Identify words as something someone said. Recommended as alternative to raw quotation marks due to work style possibilities. |
| Subscript | `H<sub>2</sub>O` | H<sub>2</sub>O | Render chemicals and math with style _and_ semantics! |
| Superscript | `E=mc<sup>2</sup>` | E=mc<sup>2</sup> | Have your nerds talk about math. |
| Raw computer output | `<samp>Hello, world!</samp>` | <samp>Hello, world!</samp> | Now you can let your nerds peek at a screen! |
| Abbreviation | `<abbr title="Cover Your Ass">CYA</abbr>` | <abbr title="Cover Your Ass">CYA</abbr> | Include the meanings of acronyms in your text. |
| Content span | `<span>Hi!</span>` | <span>Hi!</span> | Equivalent to the content division, but inside a paragraph and only for text. | 
