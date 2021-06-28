


```java
String[] temp = {"RRRRRRRRR", "GGGGGGGGG", "OOOOOOOOO", "BBBBBBBBB", "WWWWWWWWW", "YYYYYYYYY"}; 
String[] temp2 = {"RRRR", "GWGW", "OOOO", "YBYB", "WBWB", "YGYG"};
Cubot cube = new Cubot(temp) ; // makes 3x3 with input 
Cubot cube2 = new Cubot(temp2) ; // makes 2x2 with input
Cubot cube3 = new Cubot() ; // makes solved 3x3

cube.makeSolved() // converts the held cube ( 2x2 or 3x3 ) to solved state
``` 

_If you wish to convert the cube held but Cubot into its solved state in-place, then use makeSolved() as shown above_

#### How to make a Cubot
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
