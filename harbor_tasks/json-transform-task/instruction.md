# JSON Transform Task

## Objective

Transform a JSON file containing user data by filtering and reformatting specific fields.

## Input

The file `/app/users.json` contains an array of user objects with the following structure:

```json
[
  {
    "id": 1,
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "age": 28,
    "country": "USA",
    "active": true,
    "balance": 1250.50
  },
  ...
]
```

## Task

Create a Python script or shell script that:

1. Reads the input file from `/app/users.json`
2. Filters users who meet ALL of the following criteria:
   - `active` is `true`
   - `age` is greater than or equal to 25
   - `balance` is greater than 1000
3. For each filtered user, create a new object with only these fields:
   - `user_id`: the value from `id`
   - `full_name`: the value from `name`
   - `email`: the value from `email`
   - `account_balance`: the value from `balance`
4. Sort the results by `account_balance` in descending order
5. Write the output to `/app/output.json`

## Output Format

The output file `/app/output.json` should be a valid JSON array:

```json
[
  {
    "user_id": 3,
    "full_name": "Charlie Brown",
    "email": "charlie@example.com",
    "account_balance": 5500.75
  },
  {
    "user_id": 1,
    "full_name": "Alice Johnson",
    "email": "alice@example.com",
    "account_balance": 1250.50
  }
]
```

## Requirements

- Use absolute paths: `/app/users.json` and `/app/output.json`
- Output must be valid JSON with proper formatting
- Ensure the output is sorted by `account_balance` in descending order
- Only include users matching all filter criteria
