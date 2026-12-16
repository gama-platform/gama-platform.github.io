---
title: "Manipulate Dates"
---

[//]: # (keyword|concept_date)

[//]: # (keyword|type_date)
[//]: # (keyword|concept_time)
## Managing Time in Models

Some models use an abstract time in which only the number of simulation cycles matters. Others use elapsed time or calendar dates. GAMA provides variables and operators for these time representations.

## Defining the step and using time units

GAMA provides three important [global variables to manage time](GlobalSpecies#cycle):

* `cycle` (int - not modifiable): the current simulation step - this variable is incremented by 1 at each simulation step
* `step` (float - can be modified): the duration of a simulation step (in seconds). By default, the duration is one second.
* `time` (float - not modifiable): the elapsed simulation time. It is normally `cycle * step`, unless the model initializes it explicitly.

The model can change `step` in the `global` section. For example:

```
global {
    float step <- 1 #hour;
}
```

In this example, each simulation step will represent 1 hour. Time-based actions use this simulation step duration.

The value of `step` is expressed in seconds. To facilitate the definition of the step value and of all expressions based on time, GAMA provides [different built-in constant variables accessible with the "`#`" symbol](UnitsAndConstants#time-units):

* `#s` : second - 1 second
* `#mn` : minute - 60 seconds
* `#hour` : hour - 60 minutes - 3600 seconds
* `#day` : day - 24 hours - 86400 seconds
* `#week`: week - 7 days - 604800 seconds
* `#month` : month, with a duration that depends on the current simulation date
* `#year` : year, with a duration that depends on the current simulation date

## Using date values and a real calendar
A model can use calendar dates by defining the simulation start as a value of type `date`. A date represents a calendar date and time.
A date variable has several attributes:

* `year` (int): the year component of the date
* `month` (int): the month component of the date
* `day` (int): the day component of the date
* `hour` (int): the hour component of the date
* `minute` (int): the minute component of the date
* `second` (int): the second component of the date
* `day_of_week` (int): the day of the week
* `week_of_year` (int): the week of the year

A date can be created from a list of integers in this order: year, month, day, hour, minute and second.
```
date my_date <- date([2010,3,23,17,30,10]); // March 23, 2010, at 17:30:10
```
Another way consists in using a string in a supported format. For example, an ISO-style date and time can be written as follows:
```
date my_date <- date("2010-03-23T17:30:10");
```
Other accepted forms include:
```
// without time zone:
my_date3 <- date("2010-03-23 17:30:10"); 
//Dates (without time)
my_date3 <- date("20100323");
my_date3 <- date("2010-03-23");
// Dates using some patterns:
my_date3 <- date("03 23 2010","MM dd yyyy");
my_date3 <- date("01 23 20","HH mm ss");
```

The current date can be accessed through the `#now` built-in variable, which has type `date`.

In addition, GAMA provides different useful operators working on dates. For instance, it is possible to compute the duration in seconds between 2 dates using the "`-`" operator. The result is given in seconds:
```
float d <- starting_date - my_date;
```

It is also possible to add or subtract a duration (in seconds) to a date:
```
write "my_date + 10: " + (my_date + 10);
write "my_date - 10: " + (my_date - 10);
```

At last, it is possible to add or subtract a duration (in years, months, weeks, days, hours, minutes,  seconds) to a date:
```
write "my_date add_years 1: " + (my_date add_years 1);
write "my_date add_months 1: " + (my_date add_months 1);
write "my_date add_weeks 1: " + (my_date add_weeks 1);
write "my_date add_days 1: " + (my_date add_days 1);
write "my_date add_hours 1: " + (my_date add_hours 1);
write "my_date add_minutes 1: " + (my_date add_minutes 1);
write "my_date add_seconds 1: " + (my_date add_seconds 1);
		  
write "my_date subtract_years 1: " + (my_date subtract_years 1);
write "my_date subtract_months 1: " + (my_date subtract_months 1);
write "my_date subtract_weeks 1: " + (my_date subtract_weeks 1);
write "my_date subtract_days 1: " + (my_date subtract_days 1);
write "my_date subtract_hours 1: " + (my_date subtract_hours 1);
write "my_date subtract_minutes 1: " + (my_date subtract_minutes 1);
write "my_date subtract_seconds 1: " + (my_date subtract_seconds 1);
```

## Date variables in the model

Two global date variables are available:

* `starting_date`: date considered as the beginning of the simulation. If the model does not set it, GAMA initializes it to `1970-01-01 00:00:00`.
* `current_date`: current date of the simulation.

Set `starting_date` to use a calendar date as the reference for the simulation:
```
global {
    date starting_date <- date([1979,12,17,19,45,10]);
}
```

When `starting_date` is set, `current_date` is initialized to the same date and advances by the duration of `step` at each simulation step.

The duration represented by `#month` and `#year` depends on the current simulation date. For calendar-based scheduling, `every(1#month)` follows calendar month boundaries; date operators such as `add_months` are also available for calendar arithmetic.
