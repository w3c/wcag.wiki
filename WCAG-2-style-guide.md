Any updates to WCAG guidance should follow the [WAI Style Guide](https://www.w3.org/wiki/WAI_Style_Guide) and [W3C Manual of Style](https://www.w3.org/Guide/manual-of-style/), which specifies [Merriam-Webster's online dictionary](https://www.merriam-webster.com/) as the primary source for spelling, and the Chicago Manual of Style as the arbiter of style (online subscription necessary, but pick up a used copy in used bookstores anywhere).

For commonly used constructs not covered in the WAI guide, the following style and word usage guides have been started. These should be considered draft; they have not been vetted or adopted. However, they follow the most established conventions currently used in documents.

## Code

### Class is not necessary for inline code

The only thing needed is `<code>` tags (with no attributes).

### Class should be specified in code blocks

Use `<pre><code class="language-...">...</code></pre>` to get syntax highlighting on code blocks.

Include a language class (e.g. `language-html`, `language-css`, `language-javascript`) to err on the side of caution, as highlight.js sometimes changes auto-detection logic across versions.

To avoid applying syntax highlighting to a code block, add the `no-highlight` class. If the content is not code (e.g. ASCII art), omit the inner `<code>` tag instead.

## Figures and illustrations

In figure captions and references, spell out the word _figure_, numbering illustrations sequentially within the document. Separate the figure number from the captions only by a space, then capitaliz the first word of the caption. Captions are generally written as sentences with terminating punctuation. Do not use a period if the caption is only a sentence fragment.

### Example

Figure 4 A customized checkbox with light grey check (#E5E5E5), which has a contrast ratio of 5.6:1 with the purple box (#6221EA)

## Lists

List terminal punctuation and the preamble preceding lists is markedly varied through WCAG normative and non-normative language. The EO style on lists is to bias to no terminal punctuation on list items that are text fragments, unless one or more of the list items is a sentence. See https://www.w3.org/wiki/WAI_Style_Guide#Lists

## References

### Links to definitions
If there is a definition, simply enclose the definition term in anchor tags and it will be properly formed on publish, e.g.,
`<a>web page</a>`

See https://github.com/w3c/wcag#definitions for more details.

### Outside references in Related resources
The link should use the same wording as the target title and add in the source in parentheses, where useful. For instance:

[Web fonts (MDN)](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts)

### Archived references in Related resources

Any external links to the wayback machine or other preserved versions of pages should have "(archived page)" appended in addition to the source, where used, e.g., "Web fonts (MDN, archived page)"

## Word usage

Since the [terms](https://www.w3.org/Guide/manual-of-style/#Terms) section of the W3C guide is sparse, WCAG-specific word usage is being begun here.

<dl>
<dt>success criterion, success criteria</dt>
<dd>
  <ul>
    <li>Both the singular and plural terms should <em>only</em> be capitalized when accompanied by the number(s) and name(s) of one or more success criteria, which frequently occurs as part of a link name (e.g., "Refer to Success Criterion 2.2.1 Timing Adjustable").</li>
    <li>When the term stands alone (without number/name), use lowercase (e.g., "This success criterion is...").</li>
    <li>When an SC number and name are referenced, there should <strong>not</strong> be a colon in between.</li>
  </ul>
</dd>
<dt>web</dt>
  <dd>lowercase when used by itself, including as an adjective (such as "web accessibility", "web page", "web application") and a noun ("making the web accessible").</dd>
  <dd>website is one word; web page is two words</dd>
</dl>
