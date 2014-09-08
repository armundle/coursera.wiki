# Course notes
## Week 1
* Change working dir
`os.chdir(path)`
* Get current dir
`os.getcwd()`
* Get absolute path
`os.path.abspath(path)`
* Get current file path
`os.path.realpath(__file__)`
* Check if file exists
`os.path.isfile(file_path)`
* Check if dir exists
`os.path.exists(dir_path)`
* Create dir
`os.makedirs(directory)`
* Check if dir exists, else create
```
if note os.path.exists(dir_path):
os.makedirs(dir_path)
```

* Downloading a file

```
import urllib
urllib.urlretrieve(http_url, destfile)
```

* Loading flat files
```
from csv import reader
csv_reader = reader(...)
```

* Reading Excel Files
```
from csv import reader
csv_reader = reader(excelFile, dialect='excel')
```

* pandas might be a better suited package.

* Reading XML file
```
import xml.etree.ElementTree as ET
tree = ET.parse(xml_file)
root = tree.getroot()
```

* The data.table Package
``` 
import pandas
#yay
```




#References
* [File and Directory Access with Python](https://docs.python.org/2/library/os.path.html)
