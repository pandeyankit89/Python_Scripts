# Importing Data in Python

- A comprehensive reference guide covering how to import data in Python from flat files, statistical software formats, hierarchical/MATLAB files, relational databases, the web, and APIs.
---
## Table of Contents
- [1. Reading Text & Flat Files](#1-reading-text--flat-files)
  - [Plain Text Files (`open` & `with`)](#plain-text-files-open--with)
  - [Flat Files with NumPy](#flat-files-with-numpy)
  - [Flat Files with Pandas](#flat-files-with-pandas)
  - [Exploring the Working Directory](#exploring-the-working-directory)
- [2. Pickled Files](#2-pickled-files)
- [3. Excel Spreadsheets](#3-excel-spreadsheets)
- [4. Statistical Software Files](#4-statistical-software-files)
  - [SAS Files](#sas-files)
  - [Stata Files](#stata-files)
- [5. Scientific Data Formats](#5-scientific-data-formats)
  - [HDF5 Files](#hdf5-files)
  - [MATLAB (`.mat`) Files](#matlab-mat-files)
- [6. Relational Databases (SQLite & SQLAlchemy)](#6-relational-databases-sqlite--sqlalchemy)
  - [Creating a Database Engine & Querying](#creating-a-database-engine--querying)
  - [Querying with Pandas (`read_sql_query`)](#querying-with-pandas-read_sql_query)
- [7. Importing Data from the Web](#7-importing-data-from-the-web)
  - [Downloading & Loading Flat Files](#downloading--loading-flat-files)
  - [GET Requests (`urllib` & `requests`)](#get-requests-urllib--requests)
  - [Web Scraping with BeautifulSoup](#web-scraping-with-beautifulsoup)
- [8. APIs & JSON Data](#8-apis--json-data)
  - [Loading Local JSON Files](#loading-local-json-files)
  - [Connecting to APIs](#connecting-to-apis)
  - [APIs with Authentication & Streaming Data](#apis-with-authentication--streaming-data)

---

## Import map
 
| Source | Import type | Package | Main function |
|---|---|---|---|
| Local file | Plain text | Built-in | `open()` |
| Local file | Flat file, numerical | `numpy` | `np.loadtxt()` |
| Local file | Flat file, mixed types | `pandas` | `pd.read_csv()` |
| Local file | Pickle | `pickle` | `pickle.load()` |
| Local file | Excel | `pandas` | `pd.ExcelFile()`, `pd.read_excel()` |
| Local file | SAS | `sas7bdat`, `pandas` | `SAS7BDAT()`, `pd.read_sas()` |
| Local file | Stata | `pandas` | `pd.read_stata()` |
| Local file | HDF5 | `h5py` | `h5py.File()` |
| Local file | MATLAB | `scipy.io` | `loadmat()` |
| Local file | JSON | `json` | `json.load()` |
| Database | SQLite | `sqlalchemy`, `pandas` | `create_engine()`, `pd.read_sql_query()` |
| Web | File download | `urllib` | `urlretrieve()` |
| Web | HTTP GET request | `urllib`, `requests` | `urlopen()`, `requests.get()` |
| Web | Web scraping | `bs4` | `BeautifulSoup()` |
| Web | JSON API | `requests` | `r.json()` |
| Web | Twitter streaming (historical) | `tweepy` | `tweepy.Stream()` |
 
---
## 1. Reading Text & Flat Files

### Plain Text Files (`open` & `with`)

**Standard Open-Close Method:**
```python
file = open('moby_dick.txt', mode='r')
print(file.read())
file.close()
```

**Context-Manager Method (`with`):**
Using `with` automatically closes the file once the block is exited, preventing resource leaks.
```python
# Open a file as read-only and bind it to file
with open('moby_dick.txt', 'r') as file:
    print(file.read())

# Read & print the first 3 lines
with open('moby_dick.txt') as file:
    print(file.readline())
    print(file.readline())
    print(file.readline())
```

### Flat Files with NumPy
Ideal for flat files containing **numerical data**.
- `skiprows`: Specifies how many rows (not indices) to skip.
- `usecols`: Takes a list of the indices of the columns you wish to keep.

```python
import numpy as np

filename = "MNIST.txt"
data = np.loadtxt(filename, delimiter=',', skiprows=1)  # Optional: usecols=[0, 2], dtype=str
print(data)
```

### Flat Files with Pandas
Ideal for flat files containing **mixed data types**.

**Basic CSV Loading:**
```python
import pandas as pd

filename = "abc-read.csv"
data = pd.read_csv(filename)
print(data.head())
```

**Reading a Subset & Converting to a NumPy Array:**
```python
file = 'digits.csv'

# Read the first 5 rows of the file into a DataFrame
data = pd.read_csv(file, nrows=5, header=None)

# Build a numpy array from the DataFrame
data_array = data.to_numpy()
print(type(data_array))
```

**Handling Delimiters, Comments, and Missing Values:**
```python
import pandas as pd
import matplotlib.pyplot as plt

file = 'titanic_corrupt.txt'
data = pd.read_csv(file, sep='\t', comment='#', na_values=['Nothing'])
print(data.head())

# Plot 'Age' variable in a histogram
pd.DataFrame.hist(data[['Age']])
plt.xlabel('Age (years)')
plt.ylabel('count')
plt.show()
```

### Exploring the Working Directory
Use the built-in `os` library to check your current working directory and list files.
```python
import os

wd = os.getcwd()
print(os.listdir(wd))
```

---

## 2. Pickled Files

Certain Python datatypes (like lists and dictionaries) cannot be easily saved to flat files. **Serialization (pickling)** converts a Python object into a sequence of bytes (a bytestream). Use `"rb"` for **read-only binary** mode.

```python
import pickle

# Open pickle file and load data
with open('data.pkl', "rb") as file:
    d = pickle.load(file)

print(d)
print(type(d))
```

---

## 3. Excel Spreadsheets

Use `pd.ExcelFile()` to inspect sheets and `.parse()` to load them into DataFrames.

```python
import pandas as pd

file = 'battledeath.xlsx'
xls = pd.ExcelFile(file)

# Print sheet names
print(xls.sheet_names)

# Load a sheet by name
df1 = xls.parse('2004')
print(df1.head())

# Load a sheet by index
df2 = xls.parse(0)
print(df2.head())

# Parse the first sheet and rename columns
df1_renamed = xls.parse(0, skiprows=[0], names=['Country', 'AAM due to War (2002)'])
print(df1_renamed.head())

# Parse only the first column of the second sheet and rename it
df2_col = xls.parse(1, usecols=[0], skiprows=[0], names=['Country'])
print(df2_col.head())
```

---

## 4. Statistical Software Files

### SAS Files
Use the `SAS7BDAT` class from the `sas7bdat` package.

```python
import pandas as pd
import matplotlib.pyplot as plt
from sas7bdat import SAS7BDAT

# Save file to a DataFrame
with SAS7BDAT('sales.sas7bdat') as file:
    df_sas = file.to_data_frame()

print(df_sas.head())

# Plot histogram of DataFrame feature
pd.DataFrame.hist(df_sas[['P']])
plt.ylabel('count')
plt.show()
```

### Stata Files
Pandas provides `read_stata()` out of the box.

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_stata('disarea.dta')
print(df.head())

# Plot histogram of one column
pd.DataFrame.hist(df[['disa10']])
plt.xlabel('Extent of disease')
plt.ylabel('Number of countries')
plt.show()
```

---

## 5. Scientific Data Formats

### HDF5 Files
**HDF5 (Hierarchical Data Format version 5)** is the standard for storing large quantities of numerical data (GB, TB, PB).

```python
import numpy as np
import h5py
import matplotlib.pyplot as plt

file = 'LIGO_data.hdf5'
data = h5py.File(file, 'r')
print(type(data))

# Print top-level keys (e.g., meta, quality, strain)
for key in data.keys():
    print(key)

# Inspect metadata keys and values
for key in data['meta'].keys():
    print(key)

print(np.array(data['meta']['Description']), np.array(data['meta']['Detector']))

# Extract and plot strain time-series data
group = data['strain']
for key in group.keys():
    print(key)

strain = np.array(data['strain']['Strain'])
num_samples = 10000
time = np.arange(0, 1, 1 / num_samples)

plt.plot(time, strain[:num_samples])
plt.xlabel('GPS Time (s)')
plt.ylabel('strain')
plt.show()
```

### MATLAB (`.mat`) Files
- `scipy.io.loadmat()`: Read `.mat` files into a Python dictionary.
- `scipy.io.savemat()`: Write `.mat` files.
- Keys represent MATLAB variable names; values are typically `numpy.ndarray` objects.

```python
import scipy.io
import matplotlib.pyplot as plt
import numpy as np

filename = '<filename>.mat'
mat = scipy.io.loadmat(filename)

print(type(mat))              # <class 'dict'>
print(mat.keys())
print(type(mat['CYratioCyt'])) # <class 'numpy.ndarray'>
print(np.shape(mat['CYratioCyt']))

# Subset the array and plot it
data = mat['CYratioCyt'][25, 5:]
fig = plt.figure()
plt.plot(data)
plt.xlabel('time (min.)')
plt.ylabel('normalized fluorescence (measure of expression)')
plt.show()
```

---

## 6. Relational Databases (SQLite & SQLAlchemy)

### Creating a Database Engine & Querying

```python
from sqlalchemy import create_engine
import pandas as pd

# Create engine (note the three slashes for SQLite)
engine = create_engine('sqlite:///Northwind.sqlite')

# Get all table names
table_names = engine.table_names()
print(table_names)

# Method 1: Manual connect & close
con = engine.connect()
rs = con.execute("SELECT * FROM Orders")
df = pd.DataFrame(rs.fetchall())
df.columns = rs.keys()
con.close()
print(df.head())

# Method 2: Context manager (recommended)
with engine.connect() as con:
    rs = con.execute("SELECT * FROM Orders")
    df_limited = pd.DataFrame(rs.fetchmany(size=5))
    df_limited.columns = rs.keys()
print(df_limited.head())
```

### Querying with Pandas (`read_sql_query`)
Execute SQL queries directly into a DataFrame in one line.

```python
from sqlalchemy import create_engine
import pandas as pd

engine = create_engine('sqlite:///Chinook.sqlite')

# Direct Pandas method
df = pd.read_sql_query("SELECT * FROM Album", engine)
print(df.head())

# Equivalent context-manager method
with engine.connect() as con:
    rs = con.execute("SELECT * FROM Album")
    df1 = pd.DataFrame(rs.fetchall())
    df1.columns = rs.keys()

# Confirm both methods yield identical DataFrames
print(df.equals(df1))  # True
```

---

## 7. Importing Data from the Web

### Downloading & Loading Flat Files

**Save Locally with `urlretrieve`:**
```python
from urllib.request import urlretrieve
import pandas as pd

url = 'https://assets.datacamp.com/production/course_1606/datasets/winequality-red.csv'
urlretrieve(url, 'winequality-red.csv')

df = pd.read_csv('winequality-red.csv', sep=';')
print(df.head())
```

**Load Directly into Pandas (Without Saving Locally):**
```python
import matplotlib.pyplot as plt
import pandas as pd

url = 'https://assets.datacamp.com/production/course_1606/datasets/winequality-red.csv'
df = pd.read_csv(url, sep=';')
print(df.head())

# Plot first column
df.iloc[:, 0].hist()
plt.xlabel('fixed acidity (g(tartaric acid)/dm$^3$)')
plt.ylabel('count')
plt.show()
```

**Load Multi-Sheet Excel Files from URL:**
```python
import pandas as pd

url = 'https://assets.datacamp.com/course/importing_data_into_r/latitude.xls'
xls = pd.read_excel(url, sheet_name=None)  # Loads all sheets into a dict

print(xls.keys())
print(xls['1700'].head())
```

### GET Requests (`urllib` & `requests`)

**Using `urllib`:**
```python
from urllib.request import urlopen, Request

url = "https://campus.datacamp.com/courses/1606/4135?ex=2"
request = Request(url)
response = urlopen(request)

print(type(response))
html = response.read()
response.close()
```

**Using `requests` (Higher-level & simpler):**
```python
import requests

url = '<URL>'
r = requests.get(url)
text = r.text
```

### Web Scraping with BeautifulSoup
In HTML scraping, "soup" is the parsed, nested tree of tags and text extracted from a webpage. `BeautifulSoup` turns raw HTML into clean, searchable Python objects.

```python
import requests
from bs4 import BeautifulSoup

url = 'https://www.python.org/~guido/'
r = requests.get(url)
html_doc = r.text

# Create BeautifulSoup object
soup = BeautifulSoup(html_doc, 'html.parser')

# Prettify HTML
pretty_soup = soup.prettify()
print(pretty_soup)

# Extract title and page text
print(soup.title)
print(soup.get_text())

# Find all hyperlinks (<a> tags)
a_tags = soup.find_all('a')
for link in a_tags:
    print(link.get('href'))
```

---

## 8. APIs & JSON Data

### Loading Local JSON Files

```python
import json

with open("a_movie.json", "r") as json_file:
    json_data = json.load(json_file)

print(type(json_data))  # <class 'dict'>

for k, v in json_data.items():
    print(f"{k}: {v}")
```

### Connecting to APIs
The `requests` library has a built-in `.json()` method that decodes JSON responses into Python dictionaries.

**OMDb API Example:**
```python
import requests

url = 'http://www.omdbapi.com/?apikey=72bc447a&t=the+social+network'
r = requests.get(url)
print(r.text)

json_data = r.json()
for k, v in json_data.items():
    print(f"{k}: {v}")
```

**Nested JSON Example (Wikipedia API):**
```python
import requests

url = 'https://en.wikipedia.org/w/api.php?action=query&prop=extracts&format=json&exintro=&titles=pizza'

# Always include a descriptive User-Agent (Wikipedia requires this)
headers = {
    "User-Agent": "Checking out the Wikipedia API"
}

r = requests.get(url, headers=headers)
json_data = r.json()

# Access nested dictionary values
pizza_extract = json_data['query']['pages']['24768']['extract']
print(pizza_extract)
```

### APIs with Authentication & Streaming Data

> **Security Tip:** Never commit real API keys, consumer secrets, or access tokens to a public GitHub repository. Use environment variables instead.

**Connecting to a Stream (Tweepy Example):**
```python
import tweepy

consumer_key = "<YOUR_CONSUMER_KEY>"
consumer_secret = "<YOUR_CONSUMER_SECRET>"
access_token = "<YOUR_ACCESS_TOKEN>"
access_token_secret = "<YOUR_ACCESS_TOKEN_SECRET>"

stream = tweepy.Stream(consumer_key, consumer_secret, access_token, access_token_secret)
stream.filter(track=['clinton', 'trump', 'sanders', 'cruz'])
```

**Parsing Saved Tweet JSON Lines & Analyzing:**
```python
import json
import re
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load tweets from file
tweets_data_path = 'tweets.txt'
tweets_data = []

with open(tweets_data_path, "r") as tweets_file:
    for line in tweets_file:
        tweet = json.loads(line)
        tweets_data.append(tweet)

print(tweets_data[0].keys())

# Build DataFrame
df = pd.DataFrame(tweets_data, columns=['text', 'lang'])
print(df.head())

# Helper function to search for keywords
def word_in_text(word, text):
    word = word.lower()
    text = text.lower()
    return bool(re.search(word, text))

# Count mentions
[clinton, trump, sanders, cruz] = [0, 0, 0, 0]
for index, row in df.iterrows():
    clinton += word_in_text('clinton', row['text'])
    trump += word_in_text('trump', row['text'])
    sanders += word_in_text('sanders', row['text'])
    cruz += word_in_text('cruz', row['text'])

# Plot results
sns.set(color_codes=True)
cd = ['clinton', 'trump', 'sanders', 'cruz']
ax = sns.barplot(x=cd, y=[clinton, trump, sanders, cruz])
ax.set(ylabel="count")
plt.show()
```
---
