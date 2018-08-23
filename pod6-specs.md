# DRAFT - WORK IN PROGRESS 

## @tbrowder’s interpretation of portions of S26

I am currently working on the specifications and implementations for
handling Perl 6 POD abbreviated blocks and their use of the number sign
(\#) as an alias for the %config key ‘:numbered’. (My proposals for
changes follow my conclusions.)

In order to do so correctly according to S26, I have concluded the following:

+ there are four general types of pod blocks:

  1 - delimited blocks
   
     Delimited blocks consist of a ‘=begin’ line followed by its typename. Following that,
on the same line or on a continued line are optional configuration data.
Then content lines follow that are handled according to the typename.

     The block is ended with a new line consisting of  ‘=end typename’.

  2 - paragraph blocks

     Paragraph blocks consist of a ‘=for’ line followed by its typename. Configuration
data may follow in the same manner as the delimited block. Then content lines follow
that are handled according to the typename.

     The block is ended with a blank line or the beginning of a new pod plock.

  3 - abbreviated blocks

     Abbreviated blocks begin with ‘=‘ followed immediately by its typename.
Unlike the other blocks described above, the remainder of the first line
and all following non-blank lines are the contents of the block which are
handled according to the typename.

     The block is ended with a blank line or the beginning of a new pod block.

  4 - declarator blocks (**not discussed here**)

+ blocks of pod text separated by blank lines from paragraph or
  abbreviated blocks are implicitly handled as paragraph blocks

+ block typenames with all lower-case or upper-case letters (with
  or without digits) are reserved (**I assume that means any such
  name not recognized by the pod parser should result in
  an exception**)

+ currently recognized typenames are:

    a. table

    b. para

    c. code

    d. item

    e. head

    f. config

    g. input

    h. output

## Problems

Currently a pod block can have mixed content for paragraphs and other
blocks when some text is formatted and some is not. Pod renderers have
extra work to do when it is not clear what is in a @.contents array
for a text object (usually a para, defn, item, or head).

I believe we need to define an object designed to be used as either
as a text element or as a container of other objects. Currently
the paragraph object fulfills that role but its @contents array
has to be unpacked to find out the role it is playing (somewhat
like the mixed content problem in xml).

## Proposal

+ Modify the current Pod::Block::Para to have two new children:

    - $.formatted - true if @text contains formating

    - @.text - an array of intermixed strings and FormattingCode objects
      (if no text were formatted, the array would have a single string
       as its only element)

The proposal should probably be implemented in version **d** or **e**
since its impact on testing, renderers, and developers is likely to
be significant.