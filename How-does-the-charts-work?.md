## Charts
There are three type of charts in this library:
* Tree-map
* Influence Map
* Word Graph

### Tree-map
IMAGE

For the tree-map you can select 2 types of ways to show your data, with the positive weights and the negative weights. The xAIFSElement class of the [xNB_Classes.py](https://github.com/wasantac/AICharts/blob/main/chartslib/xNB_Classes.py) has a class called xAAD element which us the main input. To get this element you will need to execute the function ```set_weights()``` that receives the data (the text you want to test), a xAIFSElement which is from the output of the ```evaluation_process``` and a value (default to 400). After setting this function you can use the ```AIChart_plot_data_treemap()``` function to create your own tree-map.

This has the following arguments:
* xAAD: receives a xAAD element
* mode: to select only positive or negative elements from the dictionary of the xAAD element (default is p for positive and the other mode is n for negative)
* title: To set the tittle of the tree-map (It is defaulted to "Treemap")
* limit: It sets a limit of the amount of words to be shown (default to 0 so it will pick all of the words. if changed it will pick the limit of words specified)
* saveImg: It saves the plot to a png image (default is false)
* savePDF:  It saves the plot to a pdf file (default is false)
* saveEPS: It saves the plot to a eps file (default is false)
* show: It shows the plot with matplotlib

### Influence Map
IMAGE

The influence map is the main text but has a font size and style to determine which of the words a have a positive weight and a negative weight. To create a Influence Map it has the main input of a xAAD element that comes from the output of the ```set_weights()``` function and also needs the full text that also is an output of the ```set_weights()``` function. After that you can create the Influence Map with the ```AIChart_plot_data_Influence_Map()``` which has the following arguments:
* xAAD: receives a xAAD element
* text_list: receives a text list of the xAAD element
* title: To set the tittle of the tree-map (It is defaulted to "Treemap")
* saveImg: It saves the plot to a png image (default is false)
* savePDF:  It saves the plot to a pdf file (default is false)
* saveEPS: It saves the plot to a eps file (default is false)
* show: It shows the plot with matplotlib
* color: It sets the mode to color instead of black and white (default is false)


### Word Graph
IMAGE

The word graph is a chart that connects the words of a text with the adjacency of the words in order and also gives a node size depending on it'w weight. To create a word graph it is important to use the ```set_weights()``` function and a text list that can be done with the output of the ```set_weights()``` and a ```string.split()```. After this you can generate the word graph and it has the following arguments:
* xAAD: receives a xAAD element
* text_list: receives a text list of the xAAD element
* title: To set the tittle of the tree-map (It is defaulted to "Treemap")
* saveImg: It saves the plot to a png image (default is false)
* savePDF:  It saves the plot to a pdf file (default is false)
* saveEPS: It saves the plot to a eps file (default is false)
* show: It shows the plot with matplotlib