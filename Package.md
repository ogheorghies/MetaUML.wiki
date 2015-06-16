![](https://raw.githubusercontent.com/ogheorghies/MetaUML/master/images/docs/package-1.png)
```
Package.P("An important", "package")();
drawObject(P);
```
![](https://raw.githubusercontent.com/ogheorghies/MetaUML/master/images/docs/package-1.png)
```
Class.A("A")()();
Class.B("B")()();

Package.pA("net.foo")();
Package.pB("net.foo.bar")(A, B);

leftToRight(20)(A, B);
leftToRight(50)(pA, pB);

drawObjects(pA, pB);

clink(nest)(pB, pA);
```