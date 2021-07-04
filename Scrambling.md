# getScramble(int n, boolean check) 
### --> gives you a scramble of length `n` ( and executes it on the cube if `check` is true, just gives a scramble if `check` is false ) 

```java
Cubot cube = new Cubot(true) ;
System.out.print(cube);
String s = cube.getScramble(10, true);
System.out.println("---------------------------------------");
System.out.println("Scramble :" +  s);
System.out.print(cube);
System.out.println("---------------------------------------");
System.out.println("Undoing scramble with : " + cube.reversealg(s, true)) ; // undoes s
System.out.println("cubeState : " + cube.isSolved()); // --> true
```
<p align="center"> 
  <img width="400" src="https://cdn.discordapp.com/attachments/850164310612377640/858895144048001024/unknown.png" alt="example">
</p>
