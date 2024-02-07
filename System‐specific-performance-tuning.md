# LUMI

Building DLA-Future on LUMI may end up linking to `xpmem` (indirectly, e.g. through `hwloc`). This can have a large detrimental impact on DLA-Future performance (up to 50% slower). Cray MPICH will default to using `xpmem` for on-node messages if it's linked into an application. To explicitly opt out of using `xpmem` set the environment variable `MPICH_SMP_SINGLE_COPY_MODE=CMA`.