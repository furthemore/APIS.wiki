# Event Setup

The Event table is the core of the APIS system. This table contains the majority of the master settings for your event, where you can configure:
* The name, website, location, venue, start and end date, supported charity (if any), the location of your code of conduct, and badge printing template
* Timing of the opening and closing of the attendee, dealer, staff, and onsite registration forms
* Whether or not to allow minors to pre-register online
* What type of address data to collect for payment processing
* Email addresses to display in the event a general notification or error message needs to be displayed
* Discount codes automatically applied to certain scenarios
* Dealer pricing configuration

## Enabling Minor Pre-Registration
 
Under `Online Registration Options`, Check the `Allow online minor registration` checkbox in the event and click save. Without this enabled, the attendee registration form will prevent anyone who enters a birthdate that would make them under 18 at the first day of the event to register. The checkout page and the payment email will feature additional text that will appear when a minor is in the order, reminding them that a permission form must be filled out in order to attend. If special pricing types for minors are needed, they should be configured in `Price Levels`, given a min and max age, marked as a minor, and marked as public.

Several sections of text should be vetted by a Registration department representative before enabling this in a production environment:

* The "Why do we need this?" birthday popup text at the top of the registration-form.html template
* The minor instructions section of the checkout.html template
* The minor instructions sections of the registration_payment.html and registration_payment.txt email templates
* (optional) Any supplemental description text on minor price types

## Emails

The system sends automated emails at several points in the various registration workflows. The logic and template selection for these emails are all in the file registration/emails.py. Templates are located in the registration/templates/registration/emails folder. In a future release, these templates will be directly editable in the admin interface.

## SMTP settings

Django's SMTP setup is located in the settings.py file. 


# Price Types and Options

Coming Soon


# Setting Up Access

Coming Soon


# Payment Gateway

Coming Soon


# Global Settings

Coming Soon

## Turning On Registration Forms 

Coming Soon