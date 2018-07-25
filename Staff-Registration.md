# Staff Registration and Management

## Event Setup

A few event setup items must be done before the staff registration form can be used by anyone. 

1. The staff registration dates in the Event table must be set to allow access
1. Any new or returning staff discounts must be created and added to the Event table
1. At least one price type must be available 

Staff must have a link to register regardless of which path below applies. This is a security measure to prevent non-staff from being able to use the staff registration form.

The head of Staff Services should have an admin portal login, change/delete access to the Staff table and full access to the TempTokens table. They will be able to see Attendee and Badge table data for staff members only through the Staff table and do not need special permissions for these tables.

## A New Adventurer
New staff can enter their attendee and staff information in one form. They can also select a higher badge level if they want to. The form will automatically apply any New Staff Discount set in the Event table.

1. Generate a temporary token
1. Email registration instructions

### Generate a Temporary Token
If a new staff member has not yet registered, the first step is to generate a temporary token so they can access the staff registration form. On the TempToken list page, click Add Temp Token. The add form will generate a new unique token automatically. Enter the person's email and set a date/time to expire the token. Save the new token and return to the TempToken list page. 

### Email Registration Instructions
On the TempToken list page, select the person's token, select Send New Staff Registration Instructions from the action list and click Go. The system will generate the registration link for the token and send the new staff email template. 

### Problems?

**I didn't receive the email** - You can send them a link directly. The url pattern is https://<site root>/registration/staff/new/<token> where <site root> is your site's base APIS url and <token> is the person's temporary token. Make sure the person's token hasn't expired yet.

**My token expired** - Locate the person's token and change the Valid Until date/time to be in the future. You can use the TempToken list page to resend their link, or just have them re-use the link they have. 

**The form didn't work** - Ask them what browser they're using and to make sure they entered all required information and that any payment info is accurate. If it still doesn't work, contact your IT or website support person for help.

## "I already registered"

Attendees who have already registered can be promoted to staff. The form will automatically apply any Staff Discount set in the Event table and will take into account any money already paid. This form will not refund any badge payment the person has already paid. Contact your organization's financial officers if a refund is needed.

1. Promote the attendee
1. Email registration instructions

### Promote the Attendee

### Email Registration Instructions

### Problems

## Returning Staff

A returning staff member starts out with a copy of their previous event's data. They can make changes to most fields and can opt to register at a higher badge level if they wish. The form will automatically apply any Staff Discount set in the Event table.

1. Copy staff to current event
1. Email registration instructions

