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

## Proposals

+ Modify the current Pod::Block::Para to have two new children:

    - a string of plain text (stripped of any pod formatting)

    - an array of intermixed strings and FormattingCode objects

      The array would be empty if there were no formatted code in the original text.

  The Pod::Text object would NOT be derived from Pod::Block.

+ Create a new 