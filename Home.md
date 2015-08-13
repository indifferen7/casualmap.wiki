# How to use this thingie
## Requirements
* Java 8
* Maven 3

## Compile and package stuff
From the root directory, run the following Maven command:

	mvn clean package

## Generating maps from console
From the root directory, issue the following command to generate a map with default arguments:

	java -jar casualmap-generator/target/casualmap-console.jar

This should result in a Json object outputted directly in the terminal. While this is cool and all we most probably want to have a say about how the map turns out. For this purpose there are quite a lot of options that can be passed with the command. Let's walk through them one by one.

**-file name** outputs the Json object to the file with the specified name, e.g:

	java -jar casualmap-generator/target/casualmap-console.jar -file foo.json

**-size width[,height]** sets the map dimensions. Expects one or two integers. If the latter is omitted, both will be set to the provided value, i.e. the map will be shaped as a square. Default value is 50,50. Example:

	java -jar casualmap-generator/target/casualmap-console.jar -size 100,50

**-areaWidth min[,max]** sets the width of areas in the map in format min[,max]. Expects one or two integers. If the latter is omitted both will be set to the provided value. Default value is 6,12. In the following example, areas created will have widths ranging from 5 to 8 tiles:

	java -jar casualmap-generator/target/casualmap-console.jar -areaWidth 5,8

**-areaHeight min[,max]** sets the height of areas in the map in format min[,max]. Expects one or two integers. If the latter is omitted both will be set to the provided value. Default value is 6,12. In the following example, all areas created will be 5 tiles high.

	java -jar casualmap-generator/target/casualmap-console.jar -areaHeight 5

**-shapes shape[,shape]** sets the shapes that the map should contain in format shape[,shape]. Supported shape values as of today are RECTANGLE and CIRCLE. Default value is RECTANGLE,CIRCLE. The below example outputs only rectangles.

	java -jar casualmap-generator/target/casualmap-console.jar -shapes RECTANGLE

**-density value** sets the desired density of tiles that should be allocated in areas. The density is represented by a decimal value ranging between 0 and 1, e.g.:

	java -jar casualmap-generator/target/casualmap-console.jar -density 0.2

All these arguments can naturally be combined, like so:

	java -jar casualmap-generator/target/casualmap-console.jar -shapes rectangle -size 4 -areaWidth 2 -areaHeight 1,2 -file foo.json

The above command creates a map made up of rectangles only. It is only four by four tiles in size, and its areas are max two tiles wide and one to two tiles high. The result ends up in the file named foo.json.

## So what does my map look like?
When a map is generated and stored in a file - using the **-file** option - it is possible to view the map in a quite ugly Java FX sample application. If you generate a map with the following command: 

	java -jar casualmap-generator/target/casualmap-console.jar -shapes rectangle -size 4 -areaWidth 2 -areaHeight 1,2 -file foo.json

then you can view it in the Java FX application like so:

	java -jar casualmap-javafxsample/target/casualmap-javafx.jar --file=foo.json

As you can see, the option syntax is a bit different from the console application that generate maps. Well, Java FX has its own way of dealing with options, and consistency was not a top priority for this little sample module. Anyway, when issuing the above command, a GUI is loaded with the map generated in the prior step. For me the output looked like this:

![](https://dl.dropboxusercontent.com/u/404130/casualmap/small.png)

As you can see the map is really small, only four by four tiles wide, and contain only two areas connected with a passage. In this application, areas are coloured green and passages between them are marked with a red line.

## Map Json format
A Json serialized map is made up of five parts: areas, passages, tileDensity, width and height. The two latter define the size of the map in tiles. The maximum number of tiles that can be allocated in areas is width * height. E.g., in a square map with width and height set to 4, the maximum number of tiles is 4 * 4 = 16. An example of a map with those dimensions can be seen in the former section. As seen in the screen shot, only 8 tiles are allocated in areas. The tileDensity is therefore 8 / 16 = 0.5. Let's have a look at the Json structure for this particular map to make things a bit more concrete.

	{
	  "areas": [
	    {
	      "id": 0,
	      "tiles": [
		{
		  "x": 2,
		  "y": 2
		},
		{
		  "x": 1,
		  "y": 2
		},
		{
		  "x": 2,
		  "y": 3
		},
		{
		  "x": 1,
		  "y": 3
		}
	      ]
	    },
	    {
	      "id": 1,
	      "tiles": [
		{
		  "x": 0,
		  "y": 0
		},
		{
		  "x": 1,
		  "y": 1
		},
		{
		  "x": 0,
		  "y": 1
		},
		{
		  "x": 1,
		  "y": 0
		}
	      ]
	    }
	  ],
	  "passages": [
	    {
	      "id": 0,
	      "tileOne": {
		"x": 1,
		"y": 2
	      },
	      "tileTwo": {
		"x": 1,
		"y": 1
	      }
	    }
	  ],
	  "width": 4,
	  "height": 4,
	  "tileDensity": 0.5
	}

Areas are made up of two things: an id and an array of tiles. The id is a unique identifier for a particular area within the map, i.e. it is unique only within the context of the map. The tiles array contain all tiles that forms the current area, and the location of each tile is represented by a point (x,y) in the map.

Passages are made up of three things: an id, and two tiles. The id is a unique identifier for a particular passage within the map, i.e. it is unique only within the context of the map. The tileOne and tileTwo keys capture the two tiles that form the passage. These will always belong to different areas lined up against each other.

## FAQ (not really asked, but anyway)

### Why does areas and passages have identities?
Well, to be honest, maps generated with casualmap is not very useful without some complementary code. The idea behind identities is to allow for areas and passages to be "decorated" in a sense. Perhaps passage with identity = 12 should be locked? Or trapped? With identities we at least have a way to reference a particular passage or area.

### The map density did not turn out as I wanted..
When you specify the tile density for your map you are actually specifying the *desired* tile density. Under the hood, the map generator will generate areas until the desired tile density has been reached *or* if it cannot place any more areas in the map. The latter case will probably happen if you set the density too high, e.g. a density of 1 will most probably never be reached before the number of attempts the generator has runs out (the value 1 means that *all* tiles should be allocated in areas). The actual density is available in the resulting map, so it is up to you do decide if the value is acceptable or not. If not, try adjusting the density to something more reasonable or try again. Please note that the desired tile density will almost always be surpassed; an area usually consists of several tiles and the generator will stop generating areas once the tile density is equal to *or surpasses* the desired density value.

### I want to code my gaming client using Java
Great! The casualmap project comes with a nice little API module called casualmap-api. Include it as a dependency to your code to get some nice utilities when working with maps. Also, if your client has decent computing power, you can user casualmap-generator to generate maps directly in the client.

### I want do code my gaming client using not Java
Okay, no problem! Maps are serialized as Json so it should be no problem to get a hold of at least pre-generated maps. Generate a few maps using Java, save them for later in a file or in a database, and use them in your application. Another idea would be to set up a Java web service that the client can call to get a hold of generated maps. Naturally, you cannot use the fancy functions in casualmap-api in your client if it's not Java, but a similar API should not be that difficult to construct in other languages. Just check the source code in casualmap-api and go nuts!