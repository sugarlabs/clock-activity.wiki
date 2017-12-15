# Editing `.po` files

This will be a walk-through guide on editing the `.po` files, using `en.po`.

## Translating simple strings

```
#. TRANS: "name" option from activity.info file
#: clock.py:239
msgid "Clock"
msgstr "Clock"
```
* `msgid` refers to the string that needs to be translated.
* `msgstr` refers to the string after translation, which means that it will be in your translated language.

## Translating strings with placeholders

**You do not need to translate strings like this.**

In python, we say that **formaters**, such as `%s`, `%m` are placeholder values. This meant that the value is dependent upon what is declared in the code earlier. 

```
#. TRANS: The format used when writing the time in full
#. letters.  You must take care to use a font size large enough
#. so that kids can read it easily, but also small enough so
#. that all times combination fit on the screen, even when the
#. screen is rotated.  Pango markup:
#. http://www.pygtk.org/docs/pygtk/pango-markup-language.html
#: clock.py:136
#, python-format
msgid "<markup><span lang=\"en\" font_desc=\"Sans 20\">%s</span></markup>"
msgstr "<markup><span lang=\"en\" font_desc=\"Sans 20\">%s</span></markup>"

#msgid=msgstr
```

## Translating strings with markup

These complicated-looking strings use the Pango markup, in order to specify various style attributes, such as the font type and color. 

What you would need to translate, is **not** the markup language, but the strings that are being rendered.

```
#: clock.py:855
msgid ""
"<markup><span lang=\"en\" font_desc=\"Sans Bold 28\"><span foreground=\"white\" "
"background=\"black\"> AM </span><span foreground=\"lightgray\"> PM </span></"
"span></markup>"
msgstr ""
"<markup><span lang=\"en\" font_desc=\"Sans Bold 28\"><span foreground=\"white\" "
"background=\"black\"> AM </span><span foreground=\"lightgray\"> PM </span></"
"span></markup>"
```
Notice how each markup starts with `<markup>` and ends with `</markup>`? Following which, notice how `AM` is sandwiched between the two `<span>` opening and closing tags? This is how it works, stripped to the most basic structure:

```
<markup><span>WORD HERE</span></markup>
```

Look out for the WORD HERE instances, in this case `AM` and `PM`, and translate these two.

## Translating numbers

**You do not need to translate strings like this.**

Do always take note that numbers are never meant to be translated- if it is 50, let it remain 50.

```
#. TRANS: The language pitch (range [0 - 99], default 50 for English)
#. Look at http://espeak.sourceforge.net/commands.html for details
#: speaker.py:30
msgid "50"
msgstr "50"
```

## Translating timewriter rules

Similarly, this section uses the Pango markup and in the same manner, look for the strings contained between the tags and translate them.

However, this part can be a little confusing. The `msgid` specifies `time(h, m) => What Time Is It?`, but you are not to take this string literally and translate it. Instead, translate the timewriter rules that you have created in `test_timewriter/LANG_rules.py` (where LANG is the ISO code for your language).

```
"        time(h, m) [m < 10] => <span foreground=\"\\#005FE4\">hour(h)</span> o' "
"<span foreground=\"\\#00B20D\">min(m)</span> am_pm(h) |\n"
```
Breaking this down, we get:
```
"        time(h, m) [m < 10] => <span>**hour(h)**</span>**o'** "
"<span>**min(m)**</span>**am_pm(h)** |\n"
```
We have previously mentioned not to translate variables, such as `hour(h)`, `min(m)` and `am_pm(h)`, however, this does not mean that you cannot change their positions, but do follow these color codes:

```
Hours		blue: #005FE4
Minutes	        green: #00B20D
Seconds	        red: #E6000A (You probably never have to use this one)
Days		dark red: #B20008
Months	        purple: #5E008C
Years		brown: #9A5200
```

So essentially, what we are translating are:
```
"        time(h, m) [m < 10] => <span>hour(h)**NO**</span>o'**YES** "
"<span>min(m)**NO**</span> am_pm(h)**YES** |\n"
```

## Testing your changes locally

In your terminal:

```
cd Activities/Clock-activity #makes sure that you are in the right directory
python setup.py genpot
python setup.py dist_xo
```

Voila! Thanks Translators! 