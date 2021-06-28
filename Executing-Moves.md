# stringalg(String s)
### --> Executes the moves given as String s

```java

System.out.println("Cube state == Solved ? --> " + cube1.isSolved());
System.out.println("------------------------------------------");
System.out.println("Moves Carried Out by stringalg() : " + cube1.stringalg("R U R' U'") );
System.out.println("------------------------------------------");
System.out.println("Cube state == Solved ? --> " + cube1.isSolved());
```

<p align="center">
  <img width="250" src="https://user-images.githubusercontent.com/75845563/119398424-26dd9f80-bcf5-11eb-9f67-003c5815635b.png" alt="example">
</p


***
* reverseAlg(String s, boolean check)
###  --> reverses all the moves done ( s represents the moves executed ) if `check` is true, returns reversed String otherwise

```java
String s = "R U R' U'" ; 
System.out.println(cube.reversealg(s), false) ; // just reverses it 
System.out.println(cube.isSolved()); // --> true ( as nothing was done to the cube ) 
```