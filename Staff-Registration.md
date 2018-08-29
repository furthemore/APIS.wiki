* [Event Setup](#event-setup)
* [New Staff](#a-new-adventurer)
* [Promoting an Attendee](#i-already-registered)
* [Returning Staff](#returning-staff)
* [Administration](#administration)
  * [Staff List Page](#staff-list-page)
  * [Staff Record Page](#staff-record-page)

# Event Setup

A few event setup items must be done before the staff registration form can be used by anyone. 

1. The staff registration dates in the Event table must be set to allow access
1. Any new or returning staff discounts must be created and added to the Event table
1. At least one price type must be available 

Staff must have a link to register regardless of which path below applies. This is a security measure to prevent non-staff from being able to use the staff registration form.

The head of Staff Services should have an admin portal login, change/delete access to the Staff table and full access to the TempTokens table. They will be able to see Attendee and Badge table data for staff members only through the Staff table and do not need special permissions for these tables.

# A New Adventurer
New staff can enter their attendee and staff information in one form. They can also select a higher badge level if they want to. The form will automatically apply any New Staff Discount set in the Event table.

1. Generate a temporary token
1. Email registration instructions

## Generate a Temporary Token
If a new staff member has not yet registered, the first step is to generate a temporary token so they can access the staff registration form. On the TempToken list page, click Add Temp Token. The add form will generate a new unique token automatically. Enter the person's Email and set the Valid Until date/time to a future date. Save the new token and return to the TempToken list page. 

## Email Registration Instructions
On the TempToken list page, select the person's token, select Send New Staff Registration Instructions from the action list and click Go. The system will generate the registration link for the token and send the new staff email template. 

## Problems?

**I didn't receive the email** - You can send them a link directly. The url pattern is https://"site root"/registration/staff/new/"token" where "site root" is your site's base APIS url and "token" is the person's temporary token. Make sure the token hasn't expired yet. If it has expired, change the end date to a future date and save the token.

**My token expired** - Locate the person's token and change the Valid Until date/time to be in the future. You can use the TempToken list page to resend their link, or just have them re-use the link they have. 

**The form didn't work** - Ask them what browser they're using and to make sure they entered all required information and that any payment info is accurate. If it still doesn't work, contact your IT or website support person for help.

# "I already registered"

Attendees who have already registered can be promoted to staff. The form will automatically apply any Staff Discount set in the Event table and will take into account any money already paid. This form will not refund any badge payment the person has already paid. Contact your organization's financial officers if a refund is needed.

1. Promote the attendee
1. Email registration instructions

## Promote the Attendee

Anyone with access to the Attendee table can promote an attendee to staff. If the staff registration is handled by a different person/department than attendee registration, contact the attendee registration person/department and ask them to promote the attendee to staff. They will need enough identifying information to be able to locate the attendee record. When the record has been located, use the Promote To Staff action at the top of the list page to create a blank staff record for that attendee.

## Email Registration Instructions

After the attendee has been promoted, their mostly empty staff record should be available on the Staff list page. Select their record and use the Send Registration Instructions action to send them their registration link. 

## Problems

**I didn't receive the email** - You can send them a link directly. The url pattern is https://<site root>/registration/staff/<token> where <site root> is your site's base APIS url and <token> is the person's staff registration token. You can find the token on the person's Staff record page.

**My session expired** - Once they enter the registration form, they have one hour to complete registration before the system will force them to start over. They can re-use the link in their email to restart the process 

# Returning Staff

A returning staff member starts out with a copy of their previous event's data. They can make changes to most fields and can opt to register at a higher badge level if they wish. The form will automatically apply any Staff Discount set in the Event table.

1. Copy staff to current event
1. Email registration instructions

## Copy Staff to Current Event

On the staff list page, select the staff who are returning. Use the Copy To Event... action to verify the list of staff and select the event to copy them into. Click Copy if everything is correct, or go back to the list to modify the selected staff list. The system will make a new staff record and new blank badge for the selected event. Most fields are copied into the new record and the staff member can update most fields in the next step. They cannot change their department or title, so adjust these if necessary before sending registration links. 

## Email Registration Instructions

Select the new staff record and use the Send Registration Instructions action to send them their registration link. 

## Problems

**I didn't receive the email** - You can send them a link directly. The url pattern is https://<site root>/registration/staff/<token> where <site root> is your site's base APIS url and <token> is the person's staff registration token. You can find the token on the person's Staff record page.

**My session expired** - Once they enter the registration form, they have one hour to complete registration before the system will force them to start over. They can re-use the link in their email to restart the process.

# Administration

## Staff List Page

This page allows for sorting, filtering, searching staff in various ways. There are also a few actions that can be done for more than one staff at a time. 

### Actions 

Using any of these actions requires first selecting one or more staff records. 

**Delete Selected Staffs** - This action will not delete attendee, badge or order data. You will be shown a verification page before anything is actually deleted. This action cannot be undone.

**Send Registration Instructions** - Send the selected staff registration links and instructions for the current default event. There is no verification page for this action.

**Checkin Staff** - Mark the selected staff as checked in. You can also do this on individual staff record pages by changing the Checked In checkbox and saving the record.

**Copy to Event...** - This action will ask you to select the event to copy staff into. The event must exist, but does not need to be the default or be active in any way in order to use this action. 

### Searching and Filtering

The search bar at the top of this page will match text against names, badge names and emails. 

The filters to the right will limit the shown list to only matching events or departments. Both filter lists have a hyphen (-) at the bottom. Using the hyphen will match any staff who do not have values for that filter.

### Import and Export

Importing is not yet supported.

The Export button will ask you to pick a format and will generate a file for you to download and save. The staff export contains attendee and badge data as well as staff data.

## Staff Record Page

The information available for each staff member is divided into sections for ease of editing. The fields in each section are described below. Any required fields are marked with an asterisk (*). Fields that the staff member will never see on a form are marked with a caret (^). Fields that a staff member can see but not update are marked with a plus (+).

**General Information**

| Field Name | Description |
|------------|-------------|
| *Attendee | This field links to the attendee data associated with this staff member. |
| *RegistrationToken | This field is autogenerated by the system. Please do not change it. |
| +Title | The person’s title if they have one. |
| ^TimesheetAccess | Should this person have timesheet access? This is for future work and doesn’t do anything yet. |
| +Department | The department they belong to. |
| ^Supervisor | The attendee data associated with this staff member’s supervisor. This is for future work and doesn’t do anything yet. |
| Twitter | Their twitter handle |
| Telegram | Their telegram handle |
| *ShirtSize | Their shirt size for staff shirt purposes |
| ^Checked In | Administrative use only. If checked, this person has been checked in at the event. |

**Emergency Contact Information**

| Field Name | Description |
|------------|-------------|
| ContactName | The name of their emergency contact |
| ContactPhone | Their contact’s phone number |
| ContactRelation | The relationship to the contact person. |

**Other Information**

| Field Name | Description |
|------------|-------------|
| *SpecialSkills | Any special skills entered by the staff member. Required on the form, but not the admin portal |
| *SpecialFood | Any food restrictions or allergies. Required on the form, but not the admin portal |
| *SpecialMedical | Any special medical needs or requests. Required on the form, but not the admin portal |
| ^Notes | Any notes that Staff Services wants to keep on this person. The staff member will never see this field. |
