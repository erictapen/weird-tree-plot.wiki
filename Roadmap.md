This project needs to find it's end. It will be splitted into two simple tools, one for plotting large graphs with huge differences in node size, and the other for processing wikipedia xml dumps.

For the tree plotter:
v1.0 should contain
* config file support (done)
* multi core support (the collision detection can be parallelized) #10
* export for various vector and pixel based image formats (done, svg is somewhat ready)
* import for some other graph file formats (which?)
* clean monitoring of the plotting process (but still non-interactive, in the command line) #8

For the wikipedia xml dump parser:
v1.0 should contain
* config file support
* transparent parsing settings, so the parser could be used on different languages and different formats
