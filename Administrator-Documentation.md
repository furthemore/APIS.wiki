# Event Setup

The Event table is the core of the APIS system. This table controls the start and end dates for the various registration forms as well as what discounts and global options are available.

## Turning On Registration Forms 

Coming Soon

## Enabling Minor Pre-Registration
 
Check the EnableMinorRegistration checkbox in the event and save the event.This will turn off the 18+ birthdate check on the attendee registration form and display the minor-enabled text in the birthdate popup. The checkout page and the payment email have text that will appear when a minor is in the order.

If special minor price types are needed, they should be configured and marked as public.

Several sections of text should be vetted by a Registration department representative before enabling this in a production environment:

* The "Why do we need this?" birthday popup text at the top of the registration-form.html template
* The minor instructions section of the checkout.html template
* The minor instructions sections of the registration_payment.html and registration_payment.txt email templates
* (optional) Any supplemental description text on minor price types

# Emails

The system sends automated emails at several points in the various registration workflows. The logic and template selection for these emails are all in the file registration/emails.py. You'll need to edit this to add your organization's email addresses and change any subject lines or templates. 

**This setup will be moved to an admin page in a future release**

Templates are located in the registration/templates/registration/emails folder. They are very VERY basic and should be added to substantially before use. 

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