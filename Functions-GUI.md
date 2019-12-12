This class is Drawing the graphs from the collection. This class have the methods : initFromFile(String file)  , saveToFile(String file) , drawFunctions(int width, int height, Range rx, Range ry, int resolution) , drawFunctions(String json_file). and have the methods of ArrayList.

**drawFunctions(json_file):**

The function will draw all the functions in the object by the parameters in the Json file.

**drawFunction :**

The function will draw all the functions in the object by the parameters that the user will insert. (int width, int height, Range rx, Range ry, int resolution)

**initFromFile:**

The function will read the file line by line and build a Complex Function to every line.

**saveToFile:**

The function is saving to file all of the Complex Functions in the object.

### Example:

* for the functions :

plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0)

plus(div(1.0x+1.0,mul(mul(1.0x+3.0,1.0x-2.0),1.0x-4.0)),2.0)

div(plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0),-1.0x^4+2.4x^2+3.1)

-1.0x^4+2.4x^2+3.1

0.1x^5-1.2999999999999998x+5.0

max(max(max(max(plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0),plus(div(1.0x+1.0,mul(mul(1.0x+3.0,1.0x-2.0),1.0x-4.0)),2.0)),div(plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0),-1.0x^4+2.4x^2+3.1)),-1.0x^4+2.4x^2+3.1),0.1x^5-1.2999999999999998x+5.0)

min(min(min(min(plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0),plus(div(1.0x+1.0,mul(mul(1.0x+3.0,1.0x-2.0),1.0x-4.0)),2.0)),div(plus(-1.0x^4+2.4x^2+3.1,0.1x^5-1.2999999999999998x+5.0),-1.0x^4+2.4x^2+3.1)),-1.0x^4+2.4x^2+3.1),0.1x^5-1.2999999999999998x+5.0)

* And the parameters

`int w=1000, h=600, res=500;`

`Range rx = new Range(-10,10);`

`Range ry = new Range(-5,15);`

* The graph will be

<img width="503" alt="גבב" src="https://user-images.githubusercontent.com/57687222/70753411-5e44d000-1d3d-11ea-8a4a-961aac4c4975.png">

