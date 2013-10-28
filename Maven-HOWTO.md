### How to set-up maven dependencies

ode4j consistes of several maven artifacts.

The core artifacts contains the complete physics engine:
``` 
<dependency>
    <groupId>org.ode4j</groupId>
    <artifactId>core</artifactId>
    <version>0.2.6</version>
</dependency>
```

If you also want the tests, demos or C/C++-style wrapper, you get the complete prpject with:

```
<dependency>
    <groupId>org.ode4j</groupId>
    <artifactId>parent</artifactId>
    <version>0.2.6</version>
</dependency>
```

