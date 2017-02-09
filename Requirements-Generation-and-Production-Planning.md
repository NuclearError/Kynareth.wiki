## Original idea and user stories

I like gardening and growing vegetables. Most vegetable gardeners will have some kind of wall chart or calendar to help them plan their gardening year. I wanted to make something that would help me organise myself early in the year and look ahead to what my year would be like. Specifically, I was concerned that planting lots of seeds around the same time in the spring would lead to a glut of vegetables in summer and autumn, and I wanted to give myself the ability to plan around this.

### Original user stories

As a gardener, I want to:

* add notes to a calendar so that I can plan my gardening year
* colour-code the notes so that I can read them more easily
* monitor specific varieties of plants separately (eg. Brandywine tomatoes vs Red Robin tomatoes)

## Writing a basic calendar manually in Google Sheets

I needed a calendar quickly for actual gardening reasons and didn't have time to wait until I'd finished coding. So, I decided to write up my yearly plan in Google Sheets as a stop-gap, and in doing so I identified pain points and hassles that I hoped a single page app would remove.

[[http://i.imgur.com/xVusIkY.png|alt=Excerpt from Google Sheets calendar]]

Having written the calendar in Google Sheets, I identified the following problems that I wanted to solve:

* It was awkward to have to type out all relevant information for one plant (eg. lettuce) as separate entries
* It was difficult to keep track of the differences between planting on and sowing seed, vs the difference between outdoor and indoor planting: sowing outside is very different from planting on outside, not to mention sowing inside
* If a plant needed to be harvested in the next calendar year (eg. cauliflower planted in summer being harvested the following spring) it was hard to make this visually clear

### Further user stories identified

As a gardener using the app, I want to:

* enter all information about a plant in one input session (eg. make a note about 'cucumber' and enter all sowing, planting, harvesting info etc)
* see a read-only calendar for harvests taking place in the next calendar year
* view the notes for each month in a fixed order, eg. all sowing first, all planting out second, etc
* easily identify plants that don't follow the standard annual vegetable growing/harvesting patterns (eg. perennial herbs like catmint)
* edit or delete notes (eg. delete all references to red onions in the calendar)
* have an easy way of viewing the whole calendar at once, even if the amount of text doesn't strictly fit on one screen
