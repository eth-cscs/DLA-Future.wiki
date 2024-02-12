# LUMI

## xpmem

Building DLA-Future on LUMI may end up linking to `xpmem` (indirectly, e.g. through `hwloc`). This can have a large detrimental impact on DLA-Future performance (up to 50% slower). Cray MPICH will default to using `xpmem` for on-node messages if it's linked into an application. To explicitly opt out of using `xpmem` set the environment variable `MPICH_SMP_SINGLE_COPY_MODE=CMA`.

## MPI GPU support

If using `DLAF_WITH_MPI_GPU_SUPPORT=ON` on LUMI, the environment variable `MPICH_GPU_SUPPORT_ENABLED=1` must be set. In addition, if the application is built without Cray's compiler wrappers you must ensure that the application links against `libmpi_gtl_hsa.so`. If this isn't done during link-time, you may preload the library with the environment variable `LD_PRELOAD=/opt/cray/pe/lib64/libmpi_gtl_hsa.so.0`. This assumes the use of the system installation of HIP and MPICH.