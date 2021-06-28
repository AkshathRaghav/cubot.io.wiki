# cubeToArr()
###  --> returns the cube in the form of a String[] ( as given in the input ) 

```java
String[] temp2 = {"RRRR", "GGGG", "OOOO", "BBBB", "WWWW", "YYYY"};
Cubot cube = new Cubot(temp2) ;
String[] cubeInput = cube.cubeToArr() ;
for (String i : cubeInput) {
    System.out.print(i + " ");
}
System.out.println();
String[] temp  = {"RRRRRRRRR", "GGGGGGGGG", "OOOOOOOOO", "BBBBBBBBB", "WWWWWWWWW", "YYYYYYYYY"};
cube = new Cubot(temp) ;
cubeInput = cube.cubeToArr() ;
for (String i : cubeInput) {
    System.out.print(i + " ");
}
```
<p align="center"> 
  <img width="400" src="https://cdn.discordapp.com/attachments/850164310612377640/858898805834907698/unknown.png" alt="example">
</p>


## Why is this useful? 
Say we want to copy a Cubot to another. Now, we don't have to do the lengthy input process again. Instead, all we have to do is call the cubeToArr() method and directly insert it into the constructor of another Cubot. 
<br> 
### Let me show you -
```java 
String[] temp2 = {"RRRR", "GGGG", "OOOO", "BBBB", "WWWW", "YYYY"};
Cubot cube = new Cubot(temp2) ;
System.out.println();
String[] test = cube.cubeToArr() ;
Cubot cube2 = new Cubot(temp2) ;
System.out.println("cube and cube2 are the same ? -- " + cube.compareTo(cube2)); // -- true
```