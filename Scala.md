```
(for (i <- 1 to 20) yield "phelstbmcd" + (i.toString.reverse.padTo(4, "0").reverse.mkString) + ":11211").mkString(",")
```