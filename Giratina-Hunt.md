This page documents a successful Giratina Hunt.

# Descriptor

[This descriptor](./assets/giratina-hunt/giratina-hunt.json) was used for this
hunt. Due to the long and quick animation of Giratina it was difficult to get a
descriptor that worked. I ended up using `hls` and a variance of `0.15` and
using his gold crown as the picked spot.

# The Hunt
![Encounters](./assets/giratina-hunt/hue_v_encounter.png)

![HLS scatter plot](./assets/giratina-hunt/allowed_variance.png)

It can be seen in the above plot that I had to increase the variance from the
default descriptor's 1.0. I think this was due to the rapid movement of
Giratina during the pick. Good thing his color variance is large.

[Raw hunt data](./assets/giratina-hunt/cli-execute_*.json)

This hunt was quick, it took longer to set up the descriptor than it did for
the hunt to finish.

