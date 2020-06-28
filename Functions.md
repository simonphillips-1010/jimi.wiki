## Conversion

Convert a string into an integer:

`strToInt(<string>)` 

Convert a string into an float:

`strToFloat(<string>)`

Convert a string into an boolean:

`strToBool(<string>)`

Convert a integer into a string:

`intToStr(<int>)`

Lowercase a string:

`lower(<string>)`

Uppercase a string:

`upper(<string>)`

Convert a string to python dictionary:

`toJson(<string>)`

Convert a python dictionary into a string:

`fromJson(<dict>)`

## Date and Time

Get the current time as epoch:

`now(<milliseconds=False>)`

Get the current day:

`day()`

Get the current year:

`year()`

Get the current month:

`month()`

Get the current dateTime by format

`dt(<format="%d-%m-%Y">)`

Check if date is between given dates:

`dateBetween(<startDateStr>, <endDateStr>, <dateStr=None>)`

Check if time is between given time:

`timeBetween(<startDateStr>, <endDateStr>, <dateStr=None>)`

## Maths

Sum the provided values

`sum(*args)'

Get the length of a given variable:

`length(<var>)`

## Network

Is a given IP within a given cidr

`cidr(<address>, <addressRange>)`

Get DNS from a give IP:

`reverseDNS(<IPv4Address>)`

## String

Is a string within a string:

`contains(<string>, <contents>)`

Split a string but a substring:

`split(<string>, <spliton>, <position>)`

Count the number of occurrences of a given substring within the given string:

`strCount(<string>, <searchString>)`

Make a string by joining a list:

`join(<stringList>, <by=None>)`

