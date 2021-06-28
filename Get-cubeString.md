# cubeToSTring()
###  --> returns the cube in the form of a String ( as given in the input ) 

```java
String[] temp2 = {"RRRR", "GGGG", "OOOO", "BBBB", "WWWW", "YYYY"};
Cubot cube = new Cubot(temp2) ;
String[] cubeInput = cube.cubeToString() ;
for (String i : cubeInput) {
    System.out.print(i + " ");
}
System.out.println();
String[] temp  = {"RRRRRRRRR", "GGGGGGGGG", "OOOOOOOOO", "BBBBBBBBB", "WWWWWWWWW", "YYYYYYYYY"};
cube = new Cubot(temp) ;
cubeInput = cube.cubeToString() ;
for (String i : cubeInput) {
    System.out.print(i + " ");
}
```
<p align="center"> 
  <img width="400" src="https://user-images.githubusercontent.com/75845563/123542897-9b2eb700-d769-11eb-85ce-cbdc473b7b3b.png" alt="example">
</p>