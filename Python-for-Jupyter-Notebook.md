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

### Two-Dimensional Arrays
     X2D = np.zeros((3,5))   creates a 3 x 5 element 2-dimensional numpy array filled with zeros.
                                  You can also use len(array) to specify the length: np.zeros((len(array),5))
     X2D[i,j] = 2            assigns the value 2 to the i,j element of the array
     X1D = X2D[i, : ]        copies all members of the 2-dimension into a 1-d array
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
     XX = xMasked.compressed()    creates array XX which only contains the unmasked values and has no mask itself

Masks are cumulative so if you have multiple mask conditions, failure on any one results in the value being masked.

#### Handling astropy tables

There are astropy webpages about the table format and table manipulation. I have summarized some of the ways to manipulate tables below.

     t = Table.read('table.vot',format='votable')   read a vo table format external file in the "t" structure
     print(t.colnames)                              prints out the column name for "t"
     t[n1:n2]                                       prints rows n1 to n2 from "t"
     t[1]["colname"]                                returns the value in line 1 of "colname"
     t.columns[1]                                   returns column 1 values
     t.columns[0:2]                                 returns a new table with columns 0,1,2
     print(t)                                       prints out a subset of values from "t"
     t.show_to_browser                              prints all table values in "t" to a new browser page
     array = t["colname"]                           puts the values in the named column into the array

An astropy table includes a shadow mask array: each column in the table is astropy masked array. When you
do the command "array = t["colname"]", "array" is an array of the values and the mask. In fact, if you just execute this one command, there is not a new object created; "array" is a pointer to the array in the table structure. Thus
simple operations on "array" affect the values in the table.

BE WARNED: a = b  where a and b are numpi arrays is NOT the same as a = 1 * b. In the first case "a" is a pointer to the "b" array. In the second case, "a" and "b" start at different memory locations and hence are independent arrays.
If you later do: a = 2.0 * a, then "a" becomes a separate array and the values in "b" are not changed. If however, you
to a[i] = 2 * a[i]  then "a" remains pointing to "b" and the values of "b" are altered.

MASKING A ROW IN AN ASTROPY TABLE:

        row = t1[i]        # where "i" is the index number of the line to be masked
        idx = row._index
        cols = row._table.columns.values()   # this gets the names of all columns and put them into a list
        for col in cols:                     # this looks over the list of column names
            col.mask[i] = True               # this sets the mask to True (hidden) for the data in each column

#### Handling pandas dataframe (also From reference https://gist.github.com/bsweger/e5817488d161f37dcbd2)
     Get list from pandas DataFrame column headers                list(my_dataframe) OR list(my_dataframe.columns.values)
     List unique values in a DataFrame column                     df['Column Name'].unique()
     Convert Series datatype to numeric                           pd.to_numeric(df['Column Name'])
          (will error if column has non-numeric values)
     Convert Series datatype to numeric                           pd.to_numeric(df['Column Name'], errors='coerce')
          (changing non-numeric values to NaN)

     Grab DataFrame rows where column has certain values          df = df[df.column.isin(valuelist)]
          valuelist = ['value1', 'value2', 'value3']


     Grab DataFrame rows where column doesn't have certain values
valuelist = ['value1', 'value2', 'value3']
df = df[~df.column.isin(value_list)]

     Delete column from DataFrame
del df['column']

     Select from DataFrame using criteria from multiple columns
##### (use `|` instead of `&` to do an OR)
newdf = df[(df['column_one']>2004) & (df['column_two']==9)]

     Rename several DataFrame columns
df = df.rename(columns = {
    'col1 old name':'col1 new name',
    'col2 old name':'col2 new name',
    'col3 old name':'col3 new name',
})

     Lower-case all DataFrame column names
df.columns = map(str.lower, df.columns)

     Even more fancy DataFrame column re-naming
###### lower-case all DataFrame column names (for example)
df.rename(columns=lambda x: x.split('.')[-1], inplace=True)

     Loop through rows in a DataFrame
##### (if you must)
for index, row in df.iterrows():
    print index, row['some column']

     Much faster way to loop through DataFrame rows
##### if you can work with tuples
for row in df.itertuples():
    print(row)


### Next few examples show how to work with text data in Pandas.
     Full list of .str functions: http://pandas.pydata.org/pandas-docs/stable/text.html

     Slice values in a DataFrame column (aka Series)
df.column.str[0:2]

     Lower-case everything in a DataFrame column
df.column_name = df.column_name.str.lower()

     Get length of data in a DataFrame column
df.column_name.str.len()

     Sort dataframe by multiple columns
df = df.sort(['col1','col2','col3'],ascending=[1,1,0])

     Get top n for each group of columns in a sorted dataframe
##### (make sure dataframe is sorted first)
top5 = df.groupby(['groupingcol1', 'groupingcol2']).head(5)

     Grab DataFrame rows where specific column is null/notnull
newdf = df[df['column'].isnull()]

     Select from DataFrame using multiple keys of a hierarchical index
df.xs(('index level 1 value','index level 2 value'), level=('level 1','level 2'))




     Change all NaNs to None (useful before loading to a db)
df = df.where((pd.notnull(df)), None)

#### More pre-db insert cleanup...make a pass through the dataframe, stripping whitespace
#### from strings and changing any empty values to None

#### (not especially recommended but including here b/c I had to do this in real life one time)
df = df.applymap(lambda x: str(x).strip() if len(str(x).strip()) else None)

#### Get quick count of rows in a DataFrame
len(df.index)

#### Pivot data (with flexibility about what what
#### becomes a column and what stays a row).
#### Syntax works on Pandas >= .14
pd.pivot_table(
  df,values='cell_value',
  index=['col1', 'col2', 'col3'], ####these stay as columns; will fail silently if any of these cols have null values
  columns=['col4']) ####data values in this column become their own column




#### Change data type of DataFrame column
df.column_name = df.column_name.astype(np.int64)

#### Get rid of non-numeric values throughout a DataFrame:
for col in refunds.columns.values:
  refunds[col] = refunds[col].replace('[^0-9]+.-', '', regex=True)

#### Set DataFrame column values based on other column values 
df.loc[(df['column1'] == some_value) & (df['column2'] == some_other_value), ['column_to_change']] = new_value


#### Clean up missing values in multiple DataFrame columns
df = df.fillna({
    'col1': 'missing',
    'col2': '99.999',
    'col3': '999',
    'col4': 'missing',
    'col5': 'missing',
    'col6': '99'
})




#### Concatenate two DataFrame columns into a new, single column
#### (useful when dealing with composite keys, for example)
df['newcol'] = df['col1'].astype(str) + df['col2'].astype(str)




#### Doing calculations with DataFrame columns that have missing values
#### In example below, swap in 0 for df['col1'] cells that contain null
df['new_col'] = np.where(pd.isnull(df['col1']),0,df['col1']) + df['col2']




#### Split delimited values in a DataFrame column into two new columns
df['new_col1'], df['new_col2'] = zip(*df['original_col'].apply(lambda x: x.split(': ', 1)))

#### Collapse hierarchical column indexes
df.columns = df.columns.get_level_values(0)

#### Convert Django queryset to DataFrame
qs = DjangoModelName.objects.all()
q = qs.values()
df = pd.DataFrame.from_records(q)

#### Create a DataFrame from a Python dictionary
df = pd.DataFrame(list(a_dictionary.items()), columns = ['column1', 'column2'])

#### Get a report of all duplicate records in a dataframe, based on specific columns
dupes = df[df.duplicated(['col1', 'col2', 'col3'], keep=False)]

#### Set up formatting so larger numbers aren't displayed in scientific notation
pd.set_option('display.float_format', lambda x: '%.3f' % x)
