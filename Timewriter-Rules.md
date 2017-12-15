# Timewriter Rules

`test_timewriter/en_rules`

## A Brief Overview

What are timewriter rules? Timewriter rules are used in order to:

* Define the **minutes**

There are 60 minutes in an hour. We define the minute hand so that we can print the corresponding text. For example, if it is at the 1 minute mark, we will print "one".

```
min(1) => one
min(2) => two
...
min(60) => sixty
```

```
Example Usage:

min(m)

#m is a placeholder- a variable that takes in the minute hand input on the clock
```

* Define the **hours**

There are 24 hours in a day. We define the hour hand so that we can print the corresponding text. For example, if it is at the 1 hour mark, we will print "one".

```
hour(0) => twelve |
hour(1) => one |
...
hour(22) => ten |
hour(23) => eleven |
```

```
Example Usage:

hour(h)

#h is a placeholder- a variable that takes in the hour hand input on the clock
```

*  Declare the time for which we define **"AM" or "PM"** (morning or afternoon)

```
am_pm(h) [h < 12] => AM
am_pm(_) => PM

#We decide if it is AM or PM by judging the hour range.
#If the hour hand is **less than 12**, we say that it is in the morning.
#Else, we say that it is in the afternoon
```

```
Example Usage:

am_pm(h)

#h is a placeholder- a variable that takes in the hour hand input on the clock
#What it would return: AM or PM
```

* **Write time**

In this activity, we represent the hour hand as `h` and the minute hand as `m`. This follows the structure `time(h, m)`.

If we want to print the time for noon, we do it this way: `time(12, 0)`, where 12 is the value on the hour hand and 0 is the value on the minute hand. This meant that if we want to print the time for midnight, we would write `time(0, 0)`.

Of course, we cannot be iterating through so many different cases. We only specify the hour and minutes on these special cases, such as noon or midnight.

Conventionally:

```
time(h, m) [m < 10] => hour(h) o' min(m) am_pm(h)
time(h, m) [m >= 10] => hour(h) min(m) am_pm(h)

#Taking in the hour and minute values on the clock, if the **minute hand is less than 10**, we will print `hour(h) o' min(m) am_pm(h)`.

Eg. If h = 6 & m = 7, which means that it is 6:07 in the morning, we will print six o' seven AM.
This is done by concatenation.

```
 

## Writing timewriter rules for your language

Create a `LANG_rules.py` file in `test_timewriter`, where `LANG` is the ISO code for your language.

For example, `en_rules.py`.

### Precautions

1. The inference engine tries to find a rule whose pattern is `time(h, m)`, and the rules are scanned **in the order that they are written** until we find one that is matching, which meant that the most specific rules should be placed on the top.

2. Structure

```
time(h, m): **Pattern**
```
```
[h < 12]: **Range conditions**
```
```
=>: **Here, you can put a combination of text to be outputted or other rule calls**. 

The text is used as it is and substituted in the result. If it is a rule call, the inference engine will try again from the start to find a matching rule.

Example:

time(12, 0) => noon | #Text
time(24, 0) => midnight | #Text
time(h, 0) => number(h) o'clock | #Text("o'clock") + Rule call(number(h))
```
```
|: **End of rule**
```

3. What you would need to translate when creating your set of rules, are **not**:

* Variables, eg. `hour(h)`, `min(m)`, `time(h, m)`

These can be seen as "placeholders", and the source code references these variables, so if you change `hour(h)` and replace `hour` with the local translation of your language, it will break the code. Just see these as a kind of structure, if we define something with the **name** `x`, it will always remain as `x`.

* Numbers

4. What you would need to translate, **are**:
* Text entries, eg. `o'clock`, `noon`, `midnight`
* **Value** of the hour hand and minute hand:

```
hour(1) => #translate to one in your language
min(3) => #translate to three in your language
```

* AM and PM

### How can you check your timewriter rules?

In the terminal:

```
cd Activities/Clock-activity #this makes sure that you are in the Clock-activity directory
python timewriter.py LANG #where LANG is the ISO code for your language
```

This will display all the rules analyzed by timewriter parser, and then display all times from 0:00 to 23:59.