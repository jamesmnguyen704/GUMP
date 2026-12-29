---
title: "Check the math both ways"
date: 2026-09-18
when: "Sep 2026"
area: work
project: "Checking totals"
summary: "Every figure on a page can look reasonable on its own and still be wrong. Computing the same total two independent ways is what catches it."
rule: "Compute every money total two independent ways. 'Looks right' is not 'agrees with itself.'"
---

A page of numbers can look right line by line and still be wrong. A quantity with two digits swapped still looks like a quantity. If I only check each number against my sense of "about right," I'll pass it.

What catches it is computing the same total two independent ways. Say a made-up order is priced by the box and by the pound:

- Price per box times the number of boxes.
- Price per pound times the total weight.

Those should land on the same number. When they don't, something upstream is wrong. It could be a typo, a substitution, or a partial order. The disagreement doesn't tell me which, but it tells me to stop and find out before anything gets paid.

This works because the two paths depend on different inputs. A swapped quantity moves one total and not the other. A single check can be fooled by a single error. Two independent checks have to be fooled by two errors that happen to cancel, which is far rarer.

This is now my default on anything with money attached. It costs almost nothing, and "looks right" turned out to be a much weaker test than I thought.
