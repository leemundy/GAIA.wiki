### Import Commands for set-up

In order to have access to special functions and capabilities you need to import selected packages into your python environment. Standard one are the following:

     import numpy as np
     import matplotlib.pyplot as plt
     import numpy.ma as ma
     from astropy.table import Table

### Dealing with Arrays and sets
     X = []            makes an array with no member values (length 0)
     X = [1.0,4.0,5.0] makes a 3-member array with these values
     X.append(value)   append value to array X making X-array one longer
     Z = set()         a set is a non-ordered collection of unique entries; no duplicates allowed
     Z = set(X)        where X is an array; then Z will only contain the unique entries in X
     Z = set('abavabaf') Z will only contain "a", "b", "v", "f"
     "a" in z          tests whether "a" is in z and returns True if it is, else it returns False

### Plotting 

     plt.xlabel('X-axis Label')
     plt.ylabel('Y-axis Label')
     plt.title('Title for your plot')
     plt.xlim(1.0,5.0)            can be numbers or variables -- limits x axis on plot
     plt.ylim(1.0,5.0)            can be numbers or variables -- limits y axis on plot
     plt.ga().invert_xaxis()      reverses x-axis direction in plot
     plt.ga().invert_yaxis()      reverses y-axis direction in plot
     plt.scatter(x,y,s=1.0,c='b')      plots arrays x,y as points; s controls size of point; c controls color
     plt.scatter(x,y,s=1.0,c=z)        As above except array z is mapped into a color scale for points
     plt.colorbar()               adds a color bar to plot to correspond to "z" in plt.scatter
     plt.hist(x,nbins, c='b')     x is array of values; nbins is number of bins in histogram  
     plt.show()                   end command that force plot to be displayed; do at end of each plot   

### Masking values in arrays

Arrays can have masks associated with them which are parallel True/False Boolean arrays. When you mask an array you mark a value as not value; the value itself is not erased so if you decide to change the mask back to "valid" you see the original value. You can use the mask from one array to create a mask for another array -- but they must have the same length.

     xMasked = ma.masked_greater(x,l1)    x is array; marks invalid values of x > l1; xMasked is the x array with mask.
     xMasked = ma.masked_outside(x,l1,l2)   Marks invalid values of x outside of the interval l1,l2
     yMasked = ma.array(y,mask=XMasked.mask) copies the mask from XMasked to create the mask for the y array.

Again, a masked array has an array of values and a companion mask array. You access the mask with ".mask" appended to the name of the array. You can find out the number of unmasked values in an array with:

     xMasked.count()    so for example  print("number of unmasked values: ",xMasked.count())
     XX = xMasked.compress()    creates array XX which only contains the unmasked values and has no mask itself

Masks are cumulative so if you have multiple mask conditions, failure on any one results in the value being masked.

#### Handling astropy tables

There are astropy webpages about the table format and table manipulation. I have summarized some of the ways to manipulate tables below.

     t = Table.read('table.vot',format='votable')   read a votable format external file in the "t" structure
     print(t.colnames)                              prints out the column name for "t"
     t[n1:n2]                                       prints rows n1 to n2 from "t"
     t[1]["colname"]                                returns the value in line 1 of "colname"
     t.columns[1]                                   returns column 1 values
     t.columns[0:2]                                 returns a new table with columns 0,1,2
     print(t)                                       prints out a subset of values from "t"
     t.show_to_browser                              prints all table values in "t" to a new browser page
     array = t["colname"]                           puts the values in the named column into the array