# Inland Generator  

![Inland Generation](http://i349.photobucket.com/albums/q372/KevinMech/cliworldgen/InlandGeneration_zpsaljbt5hu.png)  
*Generate land that is within a continent, which can be optionally surrounded by water*
***

## Statement
```C#
Generator.GenerateInland(Height, Width, treeDensity);
```
In order to use this generator, call the statement above and supply the correct arguments

*Returns a map object.*

## Arguments
**Height:** *How many tiles high the map will be*
 
**Width:** *How many tiles wide the map will be*

**treeDensity:** *The amount of trees that will be generated on the map*  
*Limit: 0 - 100.   0 for none, 100 for full map*