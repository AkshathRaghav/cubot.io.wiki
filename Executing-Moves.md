# stringalg(String s)
### --> Executes the moves given as `s`. 
_Make sure that the input is separated by spaces, otherwise, Cubot will not execute the moves._

```java
Cubot cube = new Cubot(true) ; 
System.out.println("Cube state == Solved ? --> " + cube1.isSolved());
System.out.println("------------------------------------------");
System.out.println("Moves Carried Out by stringalg() : " + cube1.stringalg("R U R' U'") );
System.out.println("------------------------------------------");
System.out.println("Cube state == Solved ? --> " + cube1.isSolved());
```

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/75845563/119398424-26dd9f80-bcf5-11eb-9f67-003c5815635b.png" alt="example">
</p


---

# reverseAlg(String s, boolean check)
###  --> reverses all the moves done ( s represents the moves executed ) if  `check`  is true, returns reversed String otherwise
_Make sure that the input is separated by spaces, otherwise, Cubot will not execute the moves._
```java
Cubot cube = new Cubot(true);

String s = "R U R' U'" ;
System.out.println("Moves : " + cube.reversealg(s, false)) ; // just reverses it
System.out.println("Cube State : " + cube.isSolved());
System.out.println();
System.out.println("Moves : " +cube.reversealg(s, true)) ; // just reverses it
System.out.println("Cube State : " + cube.isSolved());
```
<p align="center">
  <img width="250" src="https://cdn.discordapp.com/attachments/850164310612377640/858886251355439104/unknown.png" alt="example">
</p
