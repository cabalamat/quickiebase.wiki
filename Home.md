# About Quickiebase

Installing software -- such as a database -- shouldn't be more complicated than a simple command-line 
command such as:

    $ sudo apt-get install thepackage

or, within Python:

    $ pip install thepackage


## Why the name?

It's called Quickiebase as it will be really quick to set up and use. Setting up will be no slower than:

```
$ pip install quickiebase
```

And using will be no slower than:

```py
import quickiebase as qb

db = qb.getDatabase("my_database") # creates the database if it doesn't already exist
employee = db.getCollection("employee") # again, creates it if it doesn't exist
employee.add({"name": "John", "job": "administrator", "location": "London", "age": 32})
#...add more employees...

print("Employees working in London:")
for e in employee.find({"location": "London"}):
   print(e)

```
