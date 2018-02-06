### 1. Imagemagick

First attempt by Renjie Tang is present at :link: https://github.com/RenjieTang/MagickTable

Code is in python -_requires python 3.5_

#### 1.1  problem

The approach is manual

- calculating the exact (x,y) where lines have to be drawn
- converting from cell index to (x,y) to draw the strings

:bangbang: _This would mean that for different sizes of images we would need to change the factor used to calculate the exact (x,y) coordinates_

### 2. Seaborn

Seaborn is a Python visualization library based on matplotlib. It provides a high-level interface for drawing attractive statistical graphics.

:link: https://seaborn.pydata.org/

:link: https://stackoverflow.com/questions/35411414/efficiently-ploting-a-table-in-csv-format-using-python/35411880?noredirect=1#comment58525355_35411880

#### 2.1 problem

This works only for numerical data. String data can't be visualized in this way

### 3. Pandas convert to png

Code in ```pandas_matplotlib.py```
:link: https://stackoverflow.com/questions/35634238/how-to-save-a-pandas-dataframe-table-as-a-png

A better looking example is in ```mpl.py```

Both these examples work for small tables, but hangs/take really long for the ```dataBig.csv``` so we can't possibly use it as is.

:question: Could we possibly tile the rendering?

### 4. Convert to HTML and then save it
