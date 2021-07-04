# toString()/System.out.println(cube) 
### --> Prints out the cube so that its easy to understand

```java
Cubot cube3x3 = new Cubot(true) ; 
Cubot cube2x2 = new Cubot(false) ; 
System.out.println(cube3x3) ; 
System.out.println(cube2x2) ; 
```
<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/75845563/120409500-a9f29b80-c36e-11eb-9f03-8e99a294bb62.png" alt="example">
</p>
<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/75845563/121994723-6dd62680-cdc3-11eb-95d6-ea590a8751c5.png" alt="example">
</p>

***

# indexString() 
### --> Prints out the cube with indexes and colors on each face of the cube pieces  ( along with [indexes](https://eli.thegreenplace.net/images/2015/row-major-3D.png) ) 
 
```java
Cubot cube3x3 = new Cubot(true) ; 
Cubot cube2x2 = new Cubot(false) ; 
System.out.println(cube3x3.indexedString()) ; 
System.out.println(cube2x2.indexedString()) ; 
```

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/75845563/119397820-4e803800-bcf4-11eb-9eb1-c156694a7613.png" alt="example">
</p>
<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/75845563/121994801-8a725e80-cdc3-11eb-9e9f-884e7f3994ba.png" alt="example">
</p>