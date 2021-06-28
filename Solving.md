

# solve() 

### --> Solves the cube and returns the solution. _( 2x2 not supported yet )_ 
Returns a warning along with the solution as well on how to fix the issue if the cube 
1. has been incorrectly entered, 
2. has an edge flipped,
3. has a corner flipped 
```java 
Cubot cube = new Cubot();
// "U2 F2 D2 U R' D2 B2 U L2 B' D' U2 F L F U' B' R' F' U F' U B L' D2 B R' B F2 R'" --> Offical WCA Scramble

cube.stringalg("U2 F2 D2 U R' D2 B2 U L2 B' D' U2 F L F U' B' R' F' U F' U B L' D2 B R' B F2 R'") ;
// scrambles

System.out.println(cube.solve());
// solves
```

![Example](https://cdn.discordapp.com/attachments/850164310612377640/858714626282750002/unknown.png)

#### This is running out of the screen itself. So when you are using the solve() method, make sure to format it however you want to. 

***

# isSolved() 
#### --> tells you if its solved 

```java
Cubot cube = new Cubot();
// "U2 F2 D2 U R' D2 B2 U L2 B' D' U2 F L F U' B' R' F' U F' U B L' D2 B R' B F2 R'" --> Offical WCA Scramble

cube.stringalg("U2 F2 D2 U R' D2 B2 U L2 B' D' U2 F L F U' B' R' F' U F' U B L' D2 B R' B F2 R'") ;
// scrambles

System.out.println(cube.solve());
// solves
```
This :arrow_up: returns `false`

