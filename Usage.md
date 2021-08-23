`grgr` provides a way to draw figures with the same grammar as `ggplot2`. If you are familiar with `ggplot2`, `grgr` will be easy to use if you take care of a few differences. This section will explain usage, focusing on those points.

# Basic usage

We will use the most basic scatter plot as an example. First, as shown in the following code, `grgr` basically takes a dataframe and visualizes it.

```python
from pandas import DataFrame
import numpy as np
import grgr.ggplot2 as g

x = np.arange(0, 10, 0.1)
y = np.random.normal(10, 2, 100)
l1 = np.random.randint(0, 3, 100)
l2 = np.random.randint(0, 3, 100)

df = DataFrame({"x": x, "y": y, "l1": l1, "l2": l2})

g.ggplot(df, g.aes("x", "y")) + \
    g.geom_point()
```

As you can see, the usage is almost the same as `ggplot2`. The only difference is that the column name of the datafrme is specified by a string. This is one of the differences from `ggplot2`.

Of course, this is also the case when calling `aes` in `geom_*`.

```python
g.ggplot() + \
    g.geom_point(df, g.aes("x", "y"))
```

Above, we learned to specify the column name as a string. Now let's see an example of using a vector directly as the argument of `aes`.

```python
x = np.arange(0, 10, 0.1)
y = np.random.normal(10, 2, 100)

g.ggplot() + \
    g.geom_point(mapping=g.aes(x, y))
```

Here the type of `x` and `y` is not a string but `numpy.ndarray`. In `grgr`, `numpy.ndarray` is interpreted as a vector, so the usage of the above example is possible.

Finally, let's specify the color of the points in the scatter plot. If you want to change the color according to the value of any column in the dataframe, you can do so with `aes(color="rowname")`. R uses strings to specify the color by name or color code, and `grgr` does it as follows.

```python
g.ggplot() + \
    g.geom_point(df, g.aes("x", "y"), color='"red"')
```

Notice the string "red". A normal string is enclosed in double or single quotation marks. But here it is enclosed in both single and double quotation marks. This is necessary so that the string can be interpreted as a string even within `R`. If you only enclose it with one or the other, it will be interpreted as a variable name, not a string. So if you want it to be interpreted as a string in `R`, you must enclose it in both single and double quotation marks.

# Summary
Here I explained how to use `grgr`. The basic usage is the same as `ggplot2`, but please note the following three points.
+ The column name of the dataframe should be specified as a string.
+ Use `numpy.ndarray` when using vectors.
+ you must enclose string in both single and double quotation marks if you want it to be interpreted as a string in `R`