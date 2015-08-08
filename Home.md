# Generating maps from console
From the root directory, issue the following command to generate a map with default arguments:

*java -jar casualmap-generator/target/casualmap-console.jar*

This should result in a Json object outputted directly in the terminal. While this is cool and all we most probably want to have a say about how the map turns out. For this purpose there are quite a lot of options that can be passed with the command - see the table below.

**-file name** outputs the Json object to the file with the specified name, e.g:

*java -jar casualmap-generator/target/casualmap-console.jar -file foo.json*

**-size width[,height]** sets the map dimensions. Expects one or two integers. If the latter is omitted, both will be set to the provided value, i.e. the map will be shaped as a square. Default value is 50,50. Example:

*java -jar casualmap-generator/target/casualmap-console.jar -size 100,50*

**-areaWidth min[,max]** sets the width of areas in the map in format min[,max]. Expects one or two integers. If the latter is omitted both will be set to the provided value. Default value is 6,12. In the following example, areas created will have widths ranging from 5 to 8 tiles:

*java -jar casualmap-generator/target/casualmap-console.jar -areaWidth 5,8*

**-areaHeight min[,max]** sets the height of areas in the map in format min[,max]. Expects one or two integers. If the latter is omitted both will be set to the provided value. Default value is 6,12. In the following example, all areas created will be 5 tiles high.

*java -jar casualmap-generator/target/casualmap-console.jar -areaHeight 5*

**-shapes shape[,shape]** sets the shapes that the map should contain in format shape[,shape]. Supported shape values as of today are RECTANGLE and CIRCLE. Default value is RECTANGLE,CIRCLE. The below example outputs only rectangles.

*java -jar casualmap-generator/target/casualmap-console.jar -shapes RECTANGLE*


