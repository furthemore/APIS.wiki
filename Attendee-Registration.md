# Event Setup

A few event setup items must be done before the attendee registration form can be used by anyone.

* The attendee registration dates in the Event table must be set to allow access
* At least one price type must be available

The head of Registration should have an admin portal login, change/delete access to the Attendee, Badge, Price Type and Price Type Options tables. They will be able to see attendee order item data through the Attendee or Badge tables.

# Price Types and Options

# Badge Numbering

Badges are not automatically numbered when an attendee registers online. This avoids reserving numbers for un-paid or duplicate entries but requires some manual work to get everyone numbered. There are actions available at the top of the Attendee List page to help with this process. Badge numbers can also be entered manually on the Attendee Record page.

Badge numbers assigned using the actions will determine the next available number and assign a number to each selected attendee in the order that they registered.

If you'd like certain individuals to have special numbers (ie - board members having lowest staff badge numbers, charity auction winners of certain attendee badge numbers, etc), either assign those numbers manually, or create a placeholder attendee with that badge number to hold it until that person has actually registered.

# Badge Printing

The badge template is defined using Badge template objects to render HTML to a PDF for printing.

The printing software does understand unicode characters, so anything an attendee enters in the badge name field should print, assuming the font supports that glyph. 

# Administration

## Attendee List Page

This page allows for sorting, filtering, searching attendees in various ways. There are also a few actions that can be done for more than one attendee at a time.

### Actions

Using any of these actions requires first selecting one or more attendee records.

**Assign badge number** - Assign badge numbers to the selected attendee records. It will start with the lowest available badge number and assign numbers in the order that the selected attendees registered. Earlier attendees will get lower numbers.

**Print Badges** - Print the selected badges using the attendee badge layout. These attendees must have assigned badge numbers.

**Assign Number and Print** - Run both the above assign badge number task and the print badges task for each selected attendee.


## Attendee Record Page

## Badge List Page


## Badge Record Page

## Price Type List Page

## Price Type Record Page

## Options List Page

## Options Record Page