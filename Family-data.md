> ⚠️ I am currently working on support for gedcomx files. Once this work is completed, the spreadsheets need to be converted to that new format.

The family data is represented in two csv-tables that the user can upload on the page:
- one for all the people
- one for all the families

## People-data

| ID  | full_name  | born  | named | gender | child_of | birthday   | place_of_birth | day_of_death | age | profession             | religion                 |
|-----|------------|-------|-------|--------|----------|------------|----------------|--------------|-----|------------------------|--------------------------|
| 0   | unknown    |       |       |        |          |            |                |              |     |                        |                          |
| 1   | John Doe   | Smith |       | male   |          | 01.09.1919 | Dirmingcan     | 10.10.2010   | 91  | professional describer | flying spaghetti monster |
| 2   | Miriam Doe |       |       | female |          | 02.02.1902 | Ohoho          | 03.03.2003   | 101 | example giver          | -                        |
| 3   | Kim Doe    |       |       | divers | 1        | 01.02.2001 |                |              | 20  |                        |                          |

As you can see, each person has the following attributes:
- `ID`: A number bigger than 0. Each ID can only exist once.
   > ⚠️ The ID `0` is reserved for the unknown person. It can be used in families with unknown partners.
- `full_name`: The full name (`surname` + `last name` [+ `(nick name)` if present])
- `born`: The last name with which the person was born
- `named`: If the last name that the person was called was different to their actual last name, place it here
- `gender`: `male`, `female` or `divers`. People with `male` gender get a blue background, people with `female` gender a red background, `divers` get a rainbow and anyone else (unspecified) get a gray one.
- `child_of`: the ID of the family that this person is a child of
- `birthday`: day the person was born, written as `DD.MM.YYYY`
- `place_of_birth`: the place where the person was born
- `day_of_death`: the day the person died, written as `DD.MM.YYYY`
- `age`: the age of the person
   > :warning: If the age is above 120 or below 0, the person will be marked as dead
- `profession`: The profession the person has / had
- `religion`: The religion of the person

## Family-data

| ID  | partner1 | partner2 |
|-----|----------|----------|
| 0   | 1        | 2        |

Families have the following attributes:
- `ID`: A number above or equal to 0 that must be unique
- `partner1` and `partner2`: the ID of any person that exists in the table above