ode4j represents ODE as if build with:

### configure/make

`./configure --enable-libccd --enable-double-precision --with-tests --with-trimesh=gimpact`

### premake4

`cd build`

`premake4 --with-demos --with-tests --with-gimpact --with-libccd --only-double gmake`

`cd gmake`

`export LD_LIBRARY_PATH=../../lib/DebugDLL` (use `DebugSingleDLL` for single precision)

`gmake`