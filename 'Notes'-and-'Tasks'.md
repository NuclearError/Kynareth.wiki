## Definition of a Note

A note is an object containing information about the annual gardening life cycle of a specific plant. The note will describe the name of the plant and which tasks need to be performed in which month of a given year.

### Assumptions about Notes

Each note must have a unique ID number, but the plant name attached to a note does not have to be unique, eg. a user can create two notes named 'peas' if they want.

A note must have a name and at least one task in order to be a valid note. Additional tasks, and a plant variety name, are both optional.

[See example of how notes are represented in JSON.](https://github.com/NuclearError/Kynareth/wiki/Example-Data:-v1)

## Definition of a Task

A task is a label that needs to display inside a specific month of a given year in order to describe a plant's life cycle. A task is defined by its own name and the month in which it occurs.

### Assumptions about Tasks

These are the following tasks available (so far):

* Sow Indoors
* Sow Outside
* Plant Outside
* Harvest

**Sow Indoors** and **Sow Outside** are mutually exclusive.

**Plant Outside** cannot be used if **Sow Outside** has already been used.

Any task can be used by itself, ie. a note can contain one task only, and it can be any of the available tasks.

Each task can only be used once per note.

Each task can only have one month assigned to it.

A task is represented in JSON like this:
````
{
"type": "Sow Indoors",
"month": "Feb"
}
````