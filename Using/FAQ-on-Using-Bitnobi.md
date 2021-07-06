_I tried using the Mozilla Firefox browser to access Bitnobi and the behaviour is different than with Chrome._
* Bitnobi currently supports the Chrome browser only and has not been tested with Firefox. 

***

_I dragged some elements onto the Workflow Canvas Editor, but I cannot connect them with arrows. Why?_
* you need to get data into the current element and press "Apply" before you can connect to the next element.
* for example say you have the dragged the elements `Importer`, `Select` and `Result` onto your canvas. First you need to upload a CSV file to the `Importer`, press "Apply" and see the Preview Data. Now you can connect the `Importer` to the `Select` element.

***

_Is it possible to perform any kind of filtering with the canvas? Say I want to select all the female patients from an imported dataset._
* To do filtering you can use the `Select` element. It allows you to attach a "where" condition to a specific column. When matching string values you can use the "like" condition to specify a matching substring.

***

_Where can I find sample code for the `Script` workflow canvas element for reading Bitnobi input data and writing Bitnobi output data to the next cell?_
* If you press the "Sample Template" button in the Script Editor, it will paste in some sample code that reads the input data and writes to output data. There are sample templates for both Python and R.

***

_How do I read in Bitnobi input data and write output data in a `Script` element using R?_
* In R scripting, the Bitnobi input data is accessible through the `get_input()` function. For example you can print the entire input set with `print(get_input())`.
* In R scripting you can write data to the next Bitnobi element with the function `write_output(data)`. 

***

_How can I read in Bitnobi input data in a `Script` element into a python pandas dataframe?_
* in a python script, the input CSV filename is available as `io.input_file` and the output CSV filename is `io.output_file`:
```
import pandas as pd
df = pd.read_csv(io.input_file)
print(df)
df.to_csv(io.output_file)
```
Here is an alternative for fetching the data from io.get_input(). 
This example also sets the dataframe column names from names in the first row. 
This allows you to reference the columns by name (e.g. df['date']).
```
import pandas as pd
# gets preview input from canvas
bitnobi_input = io.get_input()

#convert the data into dataframe
df = pd.DataFrame(bitnobi_input, columns = None)
header = list(df.iloc[0])
df = df.iloc[1:]
df.columns = header
```
* the output of `print()` statements are only visible in the `Script` editor. They are only for your debugging purposes and will not appear in the Bitnobi output data flow.

***

_What does Editor do in datasource::sql? A SQL script? To perform complex query?_
* For the SQL workflow element there are two dialogs:
  * SQL connection - defining a connection to a remote SQL server. attach a name, host, port, credentials and SQL type. Has a button for testing the connection. Once defined, this connection definition is kept for this user and can be re-used on other workflows.
  * SQL query editor - Enter the SQL query to be executed using the specified connection. Data that is retrieved is displayed in Preview and becomes a datasource for the workflow.

***

_Select Workflow Element: Is it possible to perform such filtering at once: filter to ARM column having values of 'A' or 'B' or 'C'?_
* the Select where condition is restricted to a simple comparison (e.g. <, =, like). If there is a feature that you really need, please let us know and we will consider it for our product.

***

_Join: Is this inner join (intersection) only?_
* Left outer join only. Internally this uses the MongoDB "$lookup()" function in a aggregation pipeline.

***
_What is Jupyter notebook output of a workflow? I tried and couldn't export anything._
* There is a Jupyter Notebooks docker container deployed along with Bitnobi. Exporting to Jupyter will create a .csv file in the notebook filespace. Need to open the Jupyter notebook UI to see it and can then import the .CSV into a notebook. Jupyter notebooks use the http port 8888 on the Bitnobi VM. 

***
_Can reports (graphs) be exported? I was able to create some graphs but didn't find out how to export them._
* You can send a link to another Bitnobi user for viewing one of your reports. Can also print to pdf from the Browser.

***
_Is it possible for a Bitnobi workflow to bifurcate at some point? E.g. Run two different scripts out of the same dataset._
* A Bitnobi workflow can have exactly one result set. If you want to run two different scripts on the same data source you must create two workflows.

