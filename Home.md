# To Do

## Revise exploits

Right now, an exploit hits and resolved immediately, but this is not very realistic. The problem was revealed in the sawtooth shape of the users line graph, with sporadic precipitous drops in users. Instead, we should model exploits as ongoing problems that cause loss over time, and having people on maintenance closes these problems the more they work on them. One solution is to have attack surface be a base value (10%?) plus a product of the number of current open exploits.

## Revise line graph

* The line graph starts flat, but this is hard to intuit. It should move out from the left first, and then become a [sparkline](https://en.wikipedia.org/wiki/Sparkline).

* Mark important events on the graph, such as the release of a new feature or the identification of an exploit.