Welcome to the ode4j wiki!

ode4j is a port of the ODE C/C++ physics engine. Details can be found on the [homepage](http://www.ode4j.org).

There are several ways to get started with ode4j:
* The simplest way is get the [zipped sources or jar files](https://github.com/tzaeschke/ode4j/releases) and just add them to you project. The jar files are also available through [maven](https://oss.sonatype.org/index.html#nexus-search;quick~ode4j).
* You can also checkout the sources with git, as described [here](https://github.com/tzaeschke/ode4j/wiki/Eclipse-Git-HOWTO).
* You can fully rely on maven to resolve the dependencies. This is somewhat advanced in case you intend to use the demo packages, because the demos use native lwjgl libraries which can be a bit difficult to get right with maven. This is partly described [here](https://github.com/tzaeschke/ode4j/wiki/Maven-HOWTO).

The demos require the [lwjgl](http://lwjgl.org/) libraries for the graphics. If you install them, don't forget to associate the _native_ libraries for your platform with the jar file, for example in Eclipse via `Build Path`->`Libraries`.