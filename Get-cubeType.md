# cubeState()
###  --> returns if its holding 3x3 or 2x2 
```java
String[] temp2 = {"RRRR", "GGGG", "OOOO", "BBBB", "WWWW", "YYYY"};
Cubot cube = new Cubot(temp2) ;
System.out.println(cube.cubeType());
String[] temp  = {"RRRRRRRRR", "GGGGGGGGG", "OOOOOOOOO", "BBBBBBBBB", "WWWWWWWWW", "YYYYYYYYY"};
cube = new Cubot(temp) ;
System.out.println(cube.cubeType());
```
<p align="center"> 
  <img width="150" src="https://user-images.githubusercontent.com/75845563/123542937-e0eb7f80-d769-11eb-9eb6-881d038529c1.png" alt="example">
</p>