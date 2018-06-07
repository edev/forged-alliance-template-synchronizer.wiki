Since template model proposal 2 seems to be viable, the next step is to prototype it and run it through some challenging scenarios to see if it can cope. The prototype will address only the very core of the "hard" problem here. Major input, output, and application architecture work are relatively easily resolvable and will come later.

Input: a set of (hand-created) templates as Python objects
Output: a set of generated templates as Python objects, printed to the terminal

The following Python classes will comprise the prototype:

<pre>
Unit:
    Name
    UID
    Tech Level
    Faction

UnitClass:
    Dictionary with Factions as keys and Units as values
    Required tech level (generated from Dictionary above)
    Name

BuildOrder:
    Unit
    x
    y

ClassBuildOrder:
    UnitClass
    Position

TemplateModel:
    List of Lists of BuildOrders
    List of ClassBuildOrders
    Required Tech Level (generated from BuildOrders
</pre>

A list of BuildOrders will represent a template - I'm discarding all the metadata that actually ships with templates in game.prefs files. So, the prototype will do the following:

1. Create a collection of Units, probably in a Dictionary keyed by UID strings. These Units will be the canonical representations of units and will allow for corrections where the UID string contains incorrect information. (In a final product, these will likely be persisted in a database.)
2. Create a list of UnitClasses representing the first-match-policy list to be searched.
3. Create some lists of BuildOrders representing templates read in from a game.prefs file. I will likely mirror some of my more complex templates.
3. Implement and invoke the search algorithm described in proposal 2.
4. Implement and invoke an output algorithm to generate all 4 templates based on the UnitClasses.
5. Print the output for manual inspection (as well as some possible automated testing).