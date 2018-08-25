# DRAFT - WORK IN PROGRESS 

## @tbrowder’s ruminations on Perl 6 POD

I am currently working on the specifications and implementations for
handling Perl 6 POD abbreviated blocks and their use of the number sign
(\#) as an alias for the %config key ‘:numbered’.

In the process I have realized there are some changes needed that,
if accepted, probably ought to be in version **d** or **e**.

## Problem

Currently a pod block can have mixed content for paragraphs and other
blocks when some text is formatted and some is not. Pod renderers have
extra work to do when it is not clear what is in a @contents array
for a text object (usually a para, defn, item, or head).

I believe we need to define an object designed to be used as either
a text element or as a container of other objects. Currently
the paragraph object fulfills that role but its @contents array
has to be unpacked to find out the role it is playing (somewhat
like the mixed content problem in xml).

## Proposals

+ Modify the current Pod::Block::Para to have two new attributes:

    - $.formatted - true if @text contains formating

    - @.text - an array of intermixed strings and FormattingCode objects
      (if no text were formatted, the array would have a single string
       as its only element)

    The current @.contents array would continue to be used for any child
    blocks.

+ In the Rakudo core add a method to the Pod::Block::Para that would
  return the @text as a single string stripped of any formatting.

A good side effect of the newly upgraded object would be to ease
use of formatted code in tables, headings, items, defns, and other
elements.

The proposal could be implemented in the current version, but it should
probably be implemented in version **d** or **e** since its impact on
testing, renderers, and developers is likely to be significant.
