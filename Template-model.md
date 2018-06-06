## Template model: proposal A (not viable)

I restrict the template model to be comprised of (a) a set of conditions/circumstances/rules/flags and (b) a base template that is constructed exactly from translating _one_ user template into a generic template model (i.e. a T3 PD isn't just an xeb-such-and-such, it's a generic item that can translate to a T3 PD in the UEF case, like a graph or a rule set). 

The set (a) can be generated from the 1-4 templates in the group, in which case all 4 will have the same initial set (a). The user can then modify them as needed, since the template model won't necessary be able to infer the user's preferences if they aren't expressed in the templates. For instance, if I design a Cybran template with no units above T2, the template model might not translate T2 PD to T3 UEF PD or T2 Cybran shields to T3 shields, which in fact, it might be intended to be a T3 template that simply doesn't need SAMs for some reason.

This proposal seems to neatly resolve the issue of potentially different build orders, build locations, and so on: the base template (b) determines these. Period. Moving on.

This proposal also seems to neatly resolve any ambiguity by reducing the problem to a very manageable space. There's a base template and some translation rules to apply. Easy, peasy! Definitely deterministic, provided the rules themselves are deterministic.

### Problem 1 (resolved)

But, BIG potential problem!!! Let's say that, in some template set, I use engineering stations in my UEF and Cybran templates. And let's say I MIX T2 and T3 PD in my UEF template. Now let's say all 4 templates exist and are very different. Maybe Aeon is the closest to what I want, so I choose that one as the base template for my model. I won't have my engineering stations, will I? After all, the template model can't possibly know where to put them if I base the model on anything but UEF/Cybran templates. But, hey, I guess that means it's unavoidable. Se la vie. I can always run the translation, load up the game, build the UEF translated template, redesign it in-game with engineering templates, overwrite it, and run the translation again with the UEF template as the base. This is clearly not optimal. However, doing anything better than this seems to clearly require me to have design capabilities, which places it outside project scope.

### Problem 2 (open)

Second BIG potential problem: overwriting perfectly valid templates that ARE equivalent, because of rules, e.g. clobbering mixed T2 and T3 PD. Let's say I have 3 equivalent templates: UEF, Cybran, and Seraphim. The UEF template mixes T2 and T3 PD, and I want that to be preserved. The Cybran and Seraphim match this UEF template, with appropriate translations. I just want the template system to output the Aeon one correctly without screwing up anything existing.

Now, there's an obvious solution: select any equivalent template as base, and only translate to Aeon. But I'm not likely to remember that, as a user, and I have a reasonable expectation that if I have equivalent templates, they won't be changed in the translation process! Frankly, this poses a fundamental problem for the approach of choosing a user template as the base. If there are multiple equivalent templates, the template system needs to create a template model that represents the set of equivalent templates, will output the matching templates as-is (perhaps unless the user unchecks a default-checked box), and will overwrite (only) the non-matching templates if this template model is chosen.

The approach in this proposal of choosing a base template and simply having a set of rules to transform from it doesn't seem to work well, for the above reason. Time to iterate and try again.

## Template model: proposal 2 (under consideration)

In examining a couple of potential problems on my whiteboard, a few things became apparent.

1. With proposal 1, I was thinking about the unit decisions at too high a level. While some template-model-wide data such as overall tech level and certain policy choices may be needed to make decisions in the absence of other data, the decisions need to primarily happen at the scale of individual sets of user-specified units and models built around them.

2. I can define a concept of a **unit class** such that all units in a class are the same type (e.g. all shield generators of some form), or at least, this seems at first blush to be a reasonable restriction.

3. Translations probably need to be specific to each actual unit in the template model, not at the level of the template model itself, though that larger scale can hold policy decisions.

4. A unit comparison might look like: {Cybran T2 Shield Generator, UEF T3 Shield Generator}. So, for starters, a simple graph might not be a very good fit.

So, I propose the following potential solution.

* Define a **template set** as all templates with identical names. This implies that there can be only as many templates in the set as there are factions, assuming template names are unique within a faction. _(Note: hidden IDs in template names might pose a real headache.)_

* Informally, let a **unit class** be an object that can make decisions based on various data and output specific units. For instance, a T3SD unit class might represent a shield generator that wants to be T3 but will be T2 in the case of Cybrans. Unit classes will be defined using user-specifiable metadata, presumably; they absolutely will not be distinct C# classes defined at compile-time. An instance of a unit class will know what existing units exist, which means that when it must output units, it can preserve existing unit choices or override them if desired.

* A **template model** consists of a (possible) set of **policies** that are initially inferred from templates but can be then be overridden by the user, a (possible) set of **compatible templates**, and a **unit class sequence** that represents the build orders in a generalized form. This sequence may combine unit classes with metadata, e.g. x- and y-coordinates, that are, by definition, held in common. (A template model may simply be a unit class sequence, if that provides enough information to make the necessary translations. But the construction of the unit class sequence will certainly be based on an input compatible template set.)

* Let a template model's **compatible templates** encompass some subset of the template set, as specified by the user. Let a template be compatible with a template model if each item in its build order has the same x- and y-coordinates as every corresponding item in the other templates in the subset. For instance, if a template model has templates A, B, and C, and we reference these templates' build orders as arrays, then A[i], B[i], and C[i] must all have the same x- and y-coordinates, and there must be a unit class that matches all of the unit IDs. IF either of these conditions is not met, then A, B, and C are not compatible, and no template model can be constructed from the set {A, B, C}. Instead, some compatible subset must be selected. This allows the template model to have one, deterministic build order with one, deterministic set of x- and y-coordinates for each building in the build order. As long as the compatible templates are buildable (and the user doesn't do something dumb, like make a custom rule that outputs a larger building that won't fit), any generated templates will also be buildable.

The template model construction sequence will look approximately like this:

<pre>
if the build sequences of all templates in the compatible templates set do NOT have the same length
    return error information: the templates are not compatible

for index i in the build sequences
    try to find a unit class that can accept unit i from all templates
    if exactly 1 unit class can accept all of the i-th units
        instantiate that unit class, passing in the existing units
        add the unit class to the template model's unit class sequence
        (possibly) add any policy inferences that are possible based on these units
    else if no unit class can accept all of the i-th units
        return error information: the templates are not compatible
    else, 2 or more unit classes can accept all of the i-th units
        return error information, prompt user for clarification, or choose the first matching unit class
</pre>

An immediate, but possibly "unavoidable," problem has just arisen: one must think like a programmer/computer to create new rules! If there's any ambiguity, this algorithm simply quits. It may be possible to prompt the user for clarification if there are 2 or more unit classes that can yield the same result. But that could be incredibly unwieldy. Policy decisions could also be used (even dynamically generated?) to resolve these ambiguities. Even a relatively "dumb" generated rule might be very useful since the problems might be very repetitive: a specific combination of unit IDs that's ambiguous might generate a user prompt, and that decision might create a new ad-hoc policy saying, in this exact situation, choose this unit class. With some cleverness, this can happen _after_ parsing and _before_ translation/output, so the user can resolve all conflicts with full view of the template context. So, this is possibly resolved, albeit with more developer time to implement this (very cool) system.

If this approach works, it implies a lot about what a **unit class** looks like, and it also implies the existence of some kind of policy rule inference engine. I question whether policy inferences are necessary: can't a unit class make decisions on its own, and isn't it appropriate for each unit class instance to make its own, independent decision?

To determine whether this approach is viable, I need to specify a lot more detail.

### Unit classes

Let a unit class consist of a table of units. This table has one key-value pair per faction: faction => unit_id or nil. On input, each template must match the unit_id for its faction, or the unit class isn't a match. On output, each unit class simply outputs the appropriate faction's unit. (This approach could be expanded with separate input and output tables to allow for arbitrary "translations," but I think that's beyond what I want or need here.) 

Unit classes can be applied on a first-match basis. For instance, a class list might read as follows:

<pre>
t3pd = {
    Aeon: <Aeon T2 PD>,
    Cybran: <Cybran T2 PD>,
    Seraphim: <Seraphim T2 PD>,
    UEF: <UEF T3 PD>
},
t2pd = {
    Aeon: <Aeon T2 PD>,
    Cybran: <Cybran T2 PD>,
    Seraphim: <Seraphim T2 PD>,
    UEF: <UEF T2 PD>
}
</pre>

This list implies a few things:

1. There is no ambiguity. Ever. The ordering determines which choice is made, if there is a choice to be made.
2. Unfortunately, a T2 compatible template set that does not include a UEF template will default to use t3pd, since the only difference is the UEF key-value pair. Thus, may elevate a T2 template to T3 for UEF, which is a **big** problem.
3. **Important**: if all but 1 templates in a template set are compatible, i.e. if there are 3 compatible templates and 1 incompatible, it's reasonable to _guess_ that the incompatible template is an updated template. The template set will have two possible template models, and the system can default to the 1-template model under the _guess_ that it's an update. The user will need to confirm this in some manner, perhaps by checking a box to say, yes, modify this template set.

### Problem: elevating templates' tech levels (resolved)

It's easy enough to calculate the maximum required tech level of all the templates in any given template set: do a linear pass over all of them, and store the required tech level, i.e. the minimum-tech engineer that could build it. (NOTE: this requires an abstraction layer to correct for wrong unit IDs. In other words, I can't infer tech level just from unit ID. I absolutely need more information, quite possibly bundling a dump of units.scd into some kind of units folder.)

So, suppose each unit class also has a required tech level that's generated by finding the maximum tech level of the units in its table (again, with that abstraction layer, unfortunately). In order for a unit class to match, its required tech level must be less than or equal to the maximum required tech level of all of the templates. In other words, if a particular tech-level engineer could build the original templates, then that same tech-level engineer MUST be able to build any matching unit classes. So, the system now looks loosely like the following:

<pre>
class TemplateModel
    set of compatible templates
    required tech level (auto-generated)
    ordered sequence of BuildOrders

class BuildOrder // akin to a Lua build order entry, but with a UnitClass
    unitClass
    x
    y

class UnitClass
    table of units, keyed by faction
    required tech level (auto-generated)
</pre>

### Problem: handling nils (e.g. engineering stations) (resolved)

I'll use engineering stations as my example here. As previously established, if there are no Cybran or UEF templates in a compatible template set, then the resulting templates simply can't have engineering stations. But let's say there might be. There's a corner case to be handled with care. Consider the following UnitClass table:

<pre>
engi = {
    Aeon: nil,
    Cybran: <Cybran T2 Engineering Station, Stage 1>,
    Seraphim: nil,
    UEF: <UEF T2 Engineering Station>
}
</pre>

Strictly speaking, if the compatible template set has neither a Cybran nor a UEF template, it might well match, well, _always_. As in, the algorithm can always choose nil, just like one can always choose epsilon in an NFA. However, there will be no data for xy-coordinates. So, perhaps the solution is as follows: nils are allowed, but a match requires that at least one non-nil value be matched. However, this poses a third problem.

### Problem: allowing nils breaks the simple for-loop on indices (solved)

This problem is definitely resolvable. It just requires a more nuanced approach. The problem, in short, is this: if I have an Aeon template and a Cybran template, and I match a Cybran engineering station, the two might well be compatible, but when I compare the (i+1)-th item in the Cybran build order, I need to compare it to the i-th item in the Aeon build order. This means I can't use a simple for-loop, and I also can't use a simple length check at the beginning to establish whether templates are compatible by length.

The solution is approximately as follows:

<pre>
indices = array of integers of size (number of templates), initialized to 0
while at least one index is less than the length of the corresponding build sequence
    find a matching unit class (without checking out-of-bounds build sequence indices) 
            or return error if no matching template is found. For any indices that are
            past the end of their build sequences, only nil may match those factions.
    for each i in [0, number of templates)
        if class[ templates[i].faction ] is not nil
            indices[i] += 1
</pre>

So, a nil value in a unit class's table takes on two meanings. First, it can match nothing, meaning that that faction will build nothing in that space, while at least one other faction will build something. Second, that option is still on the table at the end of the build order. (Edge case resolved!)

### Resolution

So, proposal 2 seems to be viable!