# Python Programming with Pandas
## Assignment
## Worth: 40 points

In this assignment you will learn about the `pandas` library. You will learn how to construct, inspect, and manipulate `pandas` `DataFrame`s as well as query them, summarize them, and join them with other `DataFrames`.

_If you are new to python programming, watch this 60-minute tutorial to help get started: [Learn Python in One Hour](https://www.youtube.com/watch?v=kqtD5dpn9C8&ab_channel=ProgrammingwithMosh)_

### Background
[`pandas`](https://pandas.pydata.org/pandas-docs/stable/index.html) is an open source, BSD-licensed library providing high-performance, easy-to-use data structures and data analysis tools for the Python programming language. For open source vector-based GIS, pandas provides a fundamental data model for describing vector data; namely, the [`DataFrame`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html). `panda`'s `DataFrame` class provides a structure for `Two-dimensional, size-mutable, potentially heterogeneous tabular data`. Does that sound familiar? This is essentially an attribute table, but without the spatial component. There is a spatial extension for the data frame but it will serve us better to explore the non-spatial `DataFrame` first, learn its usage, and understand how to manipulate, join, and query data that are stored in `DataFrame`s.

For this assignment we will be following lessons Hernan Rojas provided for us at https://bitbucket.org/hrojas/learn-pandas/src/master/.

#### Anaconda and Spyder
Python relies on libraries that extend the basic functionality. These libraries are installed and managed primarily by two different methods. `pip` may be more familiar to you if you have used python previously. `conda` is what we will use because it manages dependencies better and the conda library repos (aka `channels`) support the geospatial libraries better than `pip`'s `PyPi`. You can download Anaconda for your relevant operating system from [https://www.anaconda.com/](https://www.anaconda.com/)

#### Integrated Development Environment (IDE) - Spyder
When developing code or working with structured files in HTML, JSON, YAML, etc., it is helpful to use a special type of text editor that does syntax highlighting as well as more advanced functions such as being able to complete typing commands or variables because they are context-aware as well as have integrations with runtimes. For this class we will be using `Spyder`, an IDE for Python that includes smart editing, integrated runtime, and a variable explorer, allowing you to visually inspect your variables as you are running through your program. Like the geospatial libraries, this is a python library with its own dependencies and I have wrapped it up in the same docker container. Since it is a Graphical User Interface (GUI), it has special requirements for building windows and interacting with your mouse and keyboard that are slightly morecomplicated running through docker so we are going to be running them inside a browser. 


### Lessons

_Note that these lessons are in context of a jupyter notebook, wherein plots and maps can be rendered inline with the code. Since, for this
assignment we are using Spyder, we need to ignore the directives about adding this line:
``` 
# Do not include this line when plotting in spyder
%matplotlib inline
```

#### Lesson 1
Follow the following tutorial and submit a screenshot named `lesson1.png` showing your spyder desktop at the last step. It should show the graph and the most popular name.
- https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/01%20-%20Lesson.ipynb

#### Lesson 2
Follow the following tutorial and submit a screenshot named `lesson2.png` showing your spyder desktop at the last step. It should show a table of names sorted by births and the associated graph.
- https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/02%20-%20Lesson.ipynb

#### Lesson 3
Follow the following tutorial and submit a screenshot named `lesson3.png` showing your spyder desktop at the last step. It should show a figure containing the graph showing all 4 states.
- https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/03%20-%20Lesson.ipynb

#### Lesson 4
Follow the following tutorial and submit a screenshot named `lesson4.png` showing your spyder desktop at the last step. It should show the last 5 records ot `df`.
- https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/04%20-%20Lesson.ipynb

#### Lesson 5
Follow the following tutorial and submit a screenshot named `lesson5.png` showing your spyder desktop at the last step. Show the output of letterone without the index.
- https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/05%20-%20Lesson.ipynb


### Deliverable
You should have 5 screenshots `8 points each`:
- `lesson1.png`
- `lesson2.png`
- `lesson3.png`
- `lesson4.png`
- `lesson5.png`
 
Include those in a branch named `pandas` and submit a `Pull request` to merge with `master`. Do not merge!
