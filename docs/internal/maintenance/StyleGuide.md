# Style Guide

## Scope

The following style guide applies to document text and certain file names
specified below.

## Guidelines

* When referring to the project or its components, use their official names.
  Always write Zonemaster in full and with an initial capital and no other
  uppercase letters.
* Write official component names as two words separated by a space: Zonemaster
  followed by the component name. Capitalize the first letter of each word and
  write acronyms in uppercase.
* When referring to a specific technical entity, use its technical identifier,
  preserving its exact spelling, capitalization and punctuation, e.g.
  `Zonemaster-Engine` (Perl distribution), `Zonemaster::Engine` (Perl module),
  `zonemaster-engine` (GitHub repository) and `zonemaster` (GitHub
  organization).
* Case-insensitive regexes are always written out with the ignore-case flag
  (e.g. `/[a-z]/i`).
* For variable names in test case specifications each word is capitalized (e.g.
  "Domain Part"). If a word is an abbreviation, it is usually written with all
  capitals, e.g. "DNS".
* When writing Markdown documents, use lower case fragments when referring to
  internal headings' anchors, i.e. use `#objective` not `#Objective` to create
  a link to the "Objective" section.
* When linking to other documents and including the URL in the rendered text,
  put angle brackets around the URL, i.e. use the [CommonMark autolink] syntax.
  I.e. write as `<https://example.com/>` not just as `https://example.com/`.

  If the angle brackets are not included the URL is still rendered as a link on
  GitHub (per [GFM autolink] syntax), but other tools may not recognize it as a
  link.

[CommonMark autolink]: https://spec.commonmark.org/0.30/#autolinks
[GFM autolink]: https://github.github.com/gfm/#autolinks-extension-
