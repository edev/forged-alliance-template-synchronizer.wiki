# Analyzing the Problem Space

Below is my analysis of the general problem space as FA presents it. This is the first stage in designing a robust and correct solution.

## Observations: general

* It's very likely undecidable, at least without user input. So the final solution is likely to present the user with choices for resolving questions or ambiguities.
* In synchronizing templates, it's absolutely vital to _respect the user's existing templates!_ We all put a tremendous amount of time and care into building our templates. It's such a shame when a tool automatically wipes them out or mangles them!!! So, the final product should present some kind of clear final product with a review workflow that allows the user to essentially merge changes in some fashion.

## Observations: problem-solving approaches

* It's tempting, at first, to use a context-free grammar to solve this problem, but the problem space is WAY more complex than that.
* It's tempting, too, to use a context-sensitive grammar, even though they're less studied and less optimizable. Unfortunately, our "context" here comes not from adjacent elements but from parallel structures! (In other words, my Cybran template might be significantly altered by the characteristics of the UEF equivalent.)
* Some kind of rule engine seems like a likely solution, with a default rule that simply performs a character replacement in the unit ID, e.g. translating ueb1001 to urb1001, xsb1001, and uab1001. How to order the rules, i.e. how to choose one rule to apply over others (or possibly cascade them), is not known to me as of this writing.
* Various parts of this problem space seem related to graphs, but time will tell if a direct application is helpful. Unless paths become relevant, which I doubt, it's probably not very likely that graphs will actually help with decision-making.
* Analyzing an arbitrary number of potentially-equivalent templates may well involve some kind of diff or minimum edit distance algorithm in order to be reasonably intelligent about matching. Think: git diff.

## Observations: tricky situations

* What if the build orders are different (but the structures are potentially equivalent)? (Should there, perhaps, be two modes of evaluation, one based on the build order and one based on structure position?) Similarly, what if positions are different, too? Should there, perhaps, be a third mode of evaluations based simply on the final structure inventory? The only right answer may be to offer the user multiple choices. (Not everyone is as careful as I am with their templates ... or in general!)

* The system must be able to preserve differences, clearly. If possible, it would lovely to be able to merge changes, but this probably expands the problem space from a synchronizer to a designer. There are probably lots of reasons this is true, but one very simple reason is that in order to _merge_ changes, the system needs to know _where_ to put added buildings, and there are most definitely no guarantees that any space will be available. This implies a clear line of delineation: the solution I am designing is going to be able to perform **translations** between factions, but it won't aim to **merge** two or more templates into one. This may become a later stage, a separate, design-oriented problem space.

## Observations: incomplete list of basic problems to solve

* Given a unit A and a unit B, of different factions, are they "equivalent" under the (potentially user-specified) rules?