## Data Training and Testing
***
It is very important to have the data formated as in the [data formatting](https://github.com/wasantac/AICharts/wiki/Getting-Started#data-formatting) section in [getting started](https://github.com/wasantac/AICharts/wiki/Getting-Started).
***

To train the data you need to follow these steps:
1. Use the ```pre_procesing_train``` and ```pre_procesing_cat``` to get the data ready.
2. Select a category and use the ```learning_process``` function to train the data (this will return a knowledge model)
3. Get a any text to get ready for categorization process.
4. Use the ```transform``` function to get the text tokenized.
5. Use the ```evaluation_process``` that receives a text from the transform function and a knowledge model from the ```learning_process```
6. The result of the previous function is the text with the weights to determine if it is from the category selected or not.