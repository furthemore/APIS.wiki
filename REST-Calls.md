# Available Endpoints

## Attendee Registration

_Some endpoints have url or session requirements_

**/registration/**

Returns the standard attendee form for the default event.

**/registration/onsite/**

Returns the onsite registration form which does not take payment. Payment must be handled by some card-present method.

**POST: /registration/add/**

**GET: /registration/cart/**

**POST: /registration/remove/**

Remove an attendee from the cart and clear objects from the database: attendee, order items, order options

Post data schema: 

    { id: X }


**GET: /registration/abandon/**

Drop all attendees from the cart and clear the session

**POST: /registration/checkout/**

## Dealer Registration

**POST: /registration/dealer/lookup/**

**POST: /registration/dealer/add/**

**POST: /registration/dealer/checkout/**

## Staff Registration

**/registration/staff/{token}/**

This is the starting url for the staff registration workflow. The token in the url must be the registration token from the staff record.

**POST: /registration/staff/lookup/**

Lookup a staff registration using a registration token and their email address. A located staff member is loaded into the session and the user is redirected to the /registration/staff url below to continue to the staff registration form.

Post data schema: 
    { token: "", email: "" }

**/registration/staff/**

Returns the staff registration form. The staff record must be loaded into the session after a successful match using the above token url.



## Utility 

### Shirt Sizes

**GET: /registration/shirts/**

Returns a list of valid shirt sizes and their database ids

| Field    | Type        | Description     |
|----------|-------------|-----------------|
| name | string | Display name |
| id | integer | Database id, needs to be returned with the attendee’s data |

Example Return: 

    [{"name": "Small", "id": 1}, {"name": "Medium", "id": 2}, {"name": "Large", "id": 3}, {"name": "Extra Large", "id": 4}, {"name": "2x", "id": 5}, {"name": "3x", "id": 6}]

**GET: /registration/pricelevels/**

Returns a list of public price types valid for the current datetime, the base price and any options

| Field    | Type        | Description     |
|----------|-------------|-----------------|
| name | string | Display name |
| id | integer | Database id, needs to be returned with the attendee's data |
| base_price  | string  | Base cost for this price level. Will be formatted with two decimal places.  |
| description  | string  | Benefit description for display to the attendee  |
| options  | list  | List of required options that need to be chosen by the attendee and returned with their registration  |
| options; id  | int  | Database id, needs to be returned with the attendee's data   |
| options; name  | string  | Option display name  |
| options; value  | double  | Option display cost; default is 0.00  |
| options; type  | string  | One of: bool, string, int, list  |
| options; list  | list  | An array of allowed values if the option type is list  |
| options; required  | bool  | If this field is required, ex. selecting a shirt size for price levels that include one for free  |

Example Return: 

    [{"description": "Regular attendee description here", "base_price": "45.00", "options": [{"name": "Con Book", "required": false, "list": [], "value": "0.00", "type": "bool", "id": 2}], "name": "Attendee", "id": 3}, {"description": "Sponsor description", "base_price": "90.00", "options": [{"name": "Con Book", "required": false, "list": [], "value": "0.00", "type": "bool", "id": 3}, {"name": "T-shirt", "required": true, "list": [{"name": "Small", "id": 1}, {"name": "Medium", "id": 2}, {"name": "Large", "id": 3}, {"name": "Extra Large", "id": 4}, {"name": "2x", "id": 5}, {"name": "3x", "id": 6}], "value": "0.00", "type": "ShirtSizes", "id": 1}], "name": "Sponsor", "id": 4}, {"description": "Super Sponsor Description", "base_price": "150.00", "options": [{"name": "Con Book", "required": false, "list": [], "value": "0.00", "type": "bool", "id": 5}, {"name": "T-shirt", "required": true, "list": [{"name": "Small", "id": 1}, {"name": "Medium", "id": 2}, {"name": "Large", "id": 3}, {"name": "Extra Large", "id": 4}, {"name": "2x", "id": 5}, {"name": "3x", "id": 6}], "value": "0.00", "type": "ShirtSizes", "id": 4}], "name": "Super Sponsor", "id": 5}, {"description": "Elite Sponsor Description", "base_price": "235.00", "options": [{"name": "Con Book", "required": false, "list": [], "value": "0.00", "type": "bool", "id": 8}, {"name": "T-shirt", "required": true, "list": [{"name": "Small", "id": 1}, {"name": "Medium", "id": 2}, {"name": "Large", "id": 3}, {"name": "Extra Large", "id": 4}, {"name": "2x", "id": 5}, {"name": "3x", "id": 6}], "value": "0.00", "type": "ShirtSizes", "id": 7}, {"name": "Guest of Honor Dinner Tickets", "required": false, "list": [], "value": "40.00", "type": "int", "id": 6}], "name": "Elite Sponsor", "id": 6}, {"description": "Raven God description", "base_price": "675.00", "options": [{"name": "Con Book", "required": false, "list": [], "value": "0.00", "type": "bool", "id": 9}, {"name": "T-shirt", "required": true, "list": [{"name": "Small", "id": 1}, {"name": "Medium", "id": 2}, {"name": "Large", "id": 3}, {"name": "Extra Large", "id": 4}, {"name": "2x", "id": 5}, {"name": "3x", "id": 6}], "value": "0.00", "type": "ShirtSizes", "id": 10}, {"name": "Extra Guest of Honor Dinner Tickets", "required": false, "list": [], "value": "40.00", "type": "int", "id": 11}], "name": "Raven God", "id": 7}]

**GET: /registration/departments/**

The list of departments that be displayed in the volunteer interest section

| Field    | Type        | Description     |
|----------|-------------|-----------------|
| name | string | Display name |
| id | integer | Database id, needs to be returned with the attendee’s data |

Example Return: 

    [{"name": "Registration", "id": 2}, {"name": "Hospitality", "id": 3}, {"name": "Programming", "id": 4}, {"name": "Gaming", "id": 5}]
