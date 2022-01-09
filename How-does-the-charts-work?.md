## Charts
There are three type of charts in this library:
* Tree-map
* Influence Map
* Word Graph

### Tree-map
IMAGE

For the tree-map you can select 2 types of ways to show your data, with the positive weights and the negative weights. The xAIFSElement class of the [xNB_Classes.py](https://github.com/wasantac/AICharts/blob/main/chartslib/xNB_Classes.py) file has a method```define_xAAD()``` that returns a xAAD element and has an argument called mode to select which of xAAD element you want to create. if the mode argument is equal to 1 then you will use the positive elements and if the mode is 0 you will use the negative elements. After setting this function you can use the ```AIChart_plot_data_treemap()``` function to create your own tree-map.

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

This has the following arguments:
* xAAD: receives a xAAD element
* mode: to select only positive or negative elements from the dictionary of the xAAD element (default is p for positive and the other mode is n for negative)
* title: To set the tittle of the tree-map (It is defaulted to "Treemap")
* limit: It sets a limit of the amount of words to be shown (default to 0 so it will pick all of the words. if changed it will pick the limit of words specified)
* saveImg: It saves the plot to a png image (default is false)
* savePDF:  It saves the plot to a pdf file (default is false)
* saveEPS: It saves the plot to a eps file (default is false)
* show: It shows the plot with matplotlib


### Word Graph

This has the following arguments:
* xAAD: receives a xAAD element
* mode: to select only positive or negative elements from the dictionary of the xAAD element (default is p for positive and the other mode is n for negative)
* title: To set the tittle of the tree-map (It is defaulted to "Treemap")
* limit: It sets a limit of the amount of words to be shown (default to 0 so it will pick all of the words. if changed it will pick the limit of words specified)
* saveImg: It saves the plot to a png image (default is false)
* savePDF:  It saves the plot to a pdf file (default is false)
* saveEPS: It saves the plot to a eps file (default is false)
* show: It shows the plot with matplotlib