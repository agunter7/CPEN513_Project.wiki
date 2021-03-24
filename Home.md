# Google Doc Notes

[Project Notes](https://docs.google.com/document/d/1Js4uFQPK_N5DJeZZVO9CZbYlLSXSb2dCDOC1kERFFOk/edit?usp=sharing)

# RL Implementation Ideas
1) No overconsumption. If a route is blocked, RL agent determines which existing route(s) should be ripped-up, if any.

2) Negotiated-congestion. Each route is performed without considering other routes as obstructions. For each conflict, pick only a single route to keep. Granularity of decision-making can be one of:

    a) Cell granularity - When a cell is overconsumed, pick one route to get that cell. The route that is picked could still be ripped-up later, but it would keep the cell for which it was picked as an "owner". (In this scheme, would it be a good idea to let a net that owns a cell later abandon the cell?) **This is the method we currently implement**


    b) Track granularity - When nets conflict, pick a single net that will keep/own all of its current cells.

When we rip-up a route, do we always rip-up the whole thing or does it make sense to rip-up only a part of the route? (Context: 2-pin nets)