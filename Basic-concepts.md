## Peak
A **peak** is a point on the surface of a planet whose elevation is a local maximum: in every direction the elevation is lower.

### Key col
For every peak, there exists exactly one **key col**. If sea water level were to rise continuously, the key col is the last point connecting
the peak in question to any higher peak. Except for the highest (root) peak of an island it is unambiguously defined.

Conversely, every col is a key col for some (even if sometimes very minor) peak.


## Confluence
For every col, a water droplet palling on either side of the col will ultimately reach the sea.
In many cases the rivers on both sides will join waters way before reaching the world ocean,
thus defining a bordered area.

Just like many peaks can share the same prominence parent, many key cols can share the same confluence.
The special one here is the deepest col, separating the peak with the highest prominence among all those.
The parent peak will always be the highest (and by extension, through the definition of the key col, also most prominent)
in the area. The confluence is then the lowest point of that peak's dominance region.

However, in some degenerate cases one or both sides of a col may flow into an endorrheic basin.
What then?

## Separating col
For many peaks it is possible to define a **separating col** -- the lowest col that separates the
peak from a higher peak, and there are no higher peaks in the area encircled by the rivers joining
the col withits related confluence.

Often, this will be the same as the key col, but sometimes it is not. For instance, Ďumbier has a key col at Šuňava, 
which is on the main continental divide (Black - Baltic Seas). The separation col lies a bit more to the southeast
near Liptovská Teplička, at about 935 metres: both virtual droplets falling on the sides of
this would join paths at the confluence of Tisza and the Danube, and there are no higher peaks than Ďumbier within this area.

Sometimes it does not exist at all: a peak on a major – especially if the peak lies on a major ridge
and the key col's confluence is the world ocean.

Whether this is actually interesting or not remains to be decided.

## Isolation
For every peak except the highest one it is always possible to find the nearest point, peak or not, of higher elevation.
The exact coordinates of this **isolation limit point**, along with the nearest peak, should be stored.
The distance and azimuth from the original peak to the ILP, and distance from ILP to the isolation parent, can
be then computed automatically. A comment can be added to specify the relation ("southwestern ridge" or "northern flanks" or "near the summit").

### Isolation limit point