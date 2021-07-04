


```java
String[] temp = {"RRRRRRRRR", "GGGGGGGGG", "OOOOOOOOO", "BBBBBBBBB", "WWWWWWWWW", "YYYYYYYYY"}; 
String[] temp2 = {"RRRR", "GWGW", "OOOO", "YBYB", "WBWB", "YGYG"};
Cubot cube1 = new Cubot(temp) ; // makes 3x3 with input 
Cubot cube2 = new Cubot(temp2) ; // makes 2x2 with input
Cubot cube3 = new Cubot(true) ; // makes solved 3x3
Cubot cube4 = new Cubot(false) ; // makes solved 2x2
Cubot cube5 = new Cubot(cube4.cubeToArr) ; // essentially copies `cube4` into `cube5`

cube.makeSolved() // converts the held cube ( 2x2 or 3x3 ) to solved state
``` 

_If you wish to convert the cube held but Cubot into its solved state in-place, then use makeSolved() as shown above_
<br>
_If you wish to copy one Cubot object to another, use [cubeToArr()](https://github.com/AkshathRaghav/cubot.io/wiki/Get-cubeArr)_
<br> 
_If you wish to just make a solved Cubot, use either `true` or `false` in place of the String[] param_

#### How to make a Cubot with your own input 
* Add a String element to the {temp String[]} with the first letters of each color you see on a face, in row-major order. 
* While entering the White and Yellow faces, remember to keep the Green face facing you ( as shown in the pictures below ) 
* The pictures below are for 3x3, but do the same for 2x2

#### Green, White and Yellow Faces for example 
<p align="center">
  <img width="300" src="https://cdn.discordapp.com/attachments/812010624301269012/846018771907117086/Untitled_design.png" alt="cubot">
</p>
<p align="center">
  <img width="300" src="https://cdn.discordapp.com/attachments/812010624301269012/846045567205638175/Untitled_design_1.png" alt="cubot">
</p>
<p align="center">
  <img width="300" src="https://cdn.discordapp.com/attachments/812010624301269012/846039736976277556/greenyellow.png" alt="cubot">
</p>
