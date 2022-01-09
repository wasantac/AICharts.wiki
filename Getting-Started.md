## Getting stared with AICharts
***
**IT IS VERY IMPORTANT TO INSTALL THE NECESSARY LIBRARIES THAT ARE ON THE [README](https://github.com/wasantac/AICharts#readme) FILE, ALSO TO INSTALL LATEX AND INSTALL PACKAGES OF THE NLTK LIBRARY.**
***

### Running AICharts
To run the library you need to follow these steps:
1. Clone the AICHarts repository:
```bash
git clone https://github.com/wasantac/AICharts.git
```
2. Open the AICharts folder with [Visual Studio Code](https://code.visualstudio.com/) or other code editor/IDE that can run python.
3. Use the python code runner or run it yourself in the command line.

### Running an experiment
To run an experiment first you need to prepare your data set by using the [AICharts_dataset.py](https://github.com/wasantac/AICharts/blob/main/chartslib/) file. After that you will have your data prepared so you can start the training of your data with some of the functions in the the [xNB_Clasification.py](https://github.com/wasantac/AICharts/blob/main/chartslib/xNB_Clasification.py) file. After that you can visualize your information with any of the three type of charts:
* Word Graph
* Influence Map
* Treemap

You can find examples in the [examples](https://github.com/wasantac/AICharts/tree/main/examples) folder of this repository. 

## Data Formatting
If you wish you could use your own formatting but it has follow these rules:
1. For the text you first need it to have it tokenized with any natural language processor.
2. Then you need to give each of the paragraphs this format:
***
>```.I NUMBER1
>.W
>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac libero sapien. Ut ullamcorper vestibulum justo id dignissim. Phasellus >tristique, arcu vitae efficitur congue, turpis mauris maximus nunc, vel accumsan nisi dui placerat massa. Morbi tristique magna vitae purus >maximus, sit amet fringilla diam maximus. Pellentesque venenatis lectus vel metus aliquet, nec lobortis tellus commodo. Integer molestie >porta efficitur. Integer eleifend turpis quis est sodales tincidunt. Donec consequat, metus gravida porttitor ultricies, urna risus >vestibulum magna, ac blandit odio libero non orci
>```
.I NUMBER2
.W
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam ac libero sapien. Ut ullamcorper vestibulum justo id dignissim. Phasellus tristique, arcu vitae efficitur congue, turpis mauris maximus nunc, vel accumsan nisi dui placerat massa. Morbi tristique magna vitae purus maximus, sit amet fringilla diam maximus. Pellentesque venenatis lectus vel metus aliquet, nec lobortis tellus commodo. Integer molestie porta efficitur. Integer eleifend turpis quis est sodales tincidunt. Donec consequat, metus gravida porttitor ultricies, urna risus vestibulum magna, ac blandit odio libero non orci.
...
***