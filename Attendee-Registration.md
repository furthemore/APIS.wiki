# Event Setup

A few event setup items must be done before the attendee registration form can be used by anyone.

* The attendee registration dates in the Event table must be set to allow access
* At least one price type must be available

The head of Registration should have an admin portal login, change/delete access to the Attendee, Badge, Price Type and Price Type Options tables. They will be able to see attendee order item data through the Attendee or Badge tables.

# Price Types and Options

# Badge Numbering

Badges are not automatically numbered when an attendee registers online. This avoids reserving numbers for un-paid or duplicate entries but requires some manual work to get everyone numbered. There are actions available at the top of the Attendee List page to help with this process. Badge numbers can also be entered manually on the Attendee Record page.

Attendee and staff badge numbers are assigned from different pools when using the actions to assign numbers; there will be a badge number 1 for attendees and a badge number 1 for staff. Badge numbers assigned using the actions will determine the next available number and assign a number to each selected attendee in the order that they registered.

If you'd like certain individuals to have special numbers (ie - board members having lowest staff badge numbers, charity auction winners of certain attendee badge numbers, etc), either assign those numbers manually, or create a placeholder attendee with that badge number to hold it until that person has actually registered.

# Badge Printing

The badge number format is determined in the action setup in admin.py. For attendee badges, the format is 4 padded digits, so 55 becomes 0055 and 304 becomes 0304. This is done automatically and the leading zeros do not need to be in the badge number on the badge record itself. Staff badges have the letter S followed by 3 padded digits, so 55 becomes S055 and 304 becomes S304. This format can be changed in the admin.py file.

The font and the sizing and positioning of the different elements are determined in the printing setup. See the resources/nametag folder for more information. The current layout is setup for use on a Brother QL-570 label printer.

The printing software does understand unicode characters, so anything an attendee enters in the badge name field should print, assuming the font supports that glyph. 

# Administration

## Attendee List Page

This page allows for sorting, filtering, searching attendees in various ways. There are also a few actions that can be done for more than one attendee at a time.

### Actions

Using any of these actions requires first selecting one or more attendee records.

**Assign badge number** - Assign badge numbers to the selected attendee records. It will start with the lowest available badge number and assign numbers in the order that the selected attendees registered. Earlier attendees will get lower numbers.

**Print Badges** - Print the selected badges using the attendee badge layout. These attendees must have assigned badge numbers.

**Assign Number and Print** - Run both the above assign badge number task and the print badges task for each selected attendee.

**Print Dealer Badges** - Print the selected badges using the dealer badge layout. These attendees must have assigned badge numbers.

**Print Dealer Assistant Badges** - Print the selected badges using the dealer assistant badge layout. These attendees must have assigned badge numbers.

**Assign staff badge numbers** - Assigns staff badge numbers to staff attendee records. These numbers are separate from the attendee numbers, but also assign in date order. 

**Print Staff Badges** - Print the selected badges using the staff badge layout. These attendees must have assigned badge numbers.


## Attendee Record Page

## Badge List Page


## Badge Record Page

## Price Type List Page

## Price Type Record Page

## Options List Page

## Options Record Page