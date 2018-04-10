# Available Endpoints

## Form Start Pages

No post or get data required, though some have url requirements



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


