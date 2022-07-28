## What is python?

Python is a high-level, interpreted, general-purpose programming language. Its design philosophy emphasizes code readability with the use of significant indentation.

[Guido van Rossum](https://en.wikipedia.org/wiki/Guido_van_Rossum) began working on Python in the late 1980s as a successor to the [ABC programming language](https://en.wikipedia.org/wiki/ABC_(programming_language)) and first released it in 1991 as Python 0.9.0.

Python consistently ranks as one of the most popular programming languages.

Python was designed to be highly [extensible](https://en.wikipedia.org/wiki/Extensibility) via modules. A module is an object that serves as an organizational unit of Python code. Modules have a namespace containing arbitrary Python objects. This compact modularity has made it particularly popular as a means of adding programmable interfaces to existing applications. 

## What does the code look like?

```
# Import the library we use to access the sensor
from pms5003 import PMS5003
# We are going to wait between sensor readings so we don't spam too many
from time import sleep


# Create an object representing our sensor
pms5003 = PMS5003()

# Repeat this as long as the program is running
while True:
    # Read the data from the sensor
    pms_reading = pms5003.read()

    # Access and print three specific pieces of data returned by the PM sensor
    print("PM 1.0: %d" % pms_reading.pm_ug_per_m3(1.0))
    print("PM 2.5: %d" % pms_reading.pm_ug_per_m3(2.5))
    print("PM 10.0: %d" % pms_reading.pm_ug_per_m3(10))
    print("")

    # Wait for one second before attempting to read from the sensor again
    sleep(1)
```

Let's look through a few things about this code.

### The first line is:
```
# Import the library we use to access the sensor
```

The `#` hashtag indicates a comment. A comment starts with a `#` character and runs to the end of the line. 

The computer ignores comments, but they’re invaluable for helping people (including your future self) understand and use scripts. The only caveat is that each time you modify the script, you should check that the comment is still accurate: an explanation that sends the reader in the wrong direction is worse than none at all. 

### Moving on to line 2 and 3 with the usage `from` and `import`.

```
# Import the library we use to access the sensor
from pms5003 import PMS5003
# We are going to wait between sensor readings so we don't spam too many
from time import sleep
```

Python code in one [module](https://docs.python.org/3/glossary.html#term-module) gains access to the code in another module by the process of [importing](https://docs.python.org/3/glossary.html#term-importing) it. The [import](https://docs.python.org/3/reference/simple_stmts.html#import) statement is the most common way of invoking the import machinery, but it is not the only way. 

The [import](https://docs.python.org/3/reference/simple_stmts.html#import) statement combines two operations; it searches for the named module, then it binds the results of that search to a name in the local scope. If the named module cannot be found, a [ModuleNotFoundError](https://docs.python.org/3/library/exceptions.html#ModuleNotFoundError) is raised.

The first module is pms5003: https://pypi.org/project/pms5003/
The second module is time: https://docs.python.org/3/library/time.html

The `import` indicates the function that is associated with the module. The `pms5003` gets the `PMS5003` function to connect and control the particulate matter sensor. The `time` gets the `sleep` function which suspends execution for the given number of seconds.

### Objects and Variables

In Python, one of the most important concepts to understand is that there is a difference between variables and the objects associated with those variables. In Python, variables and the objects they point to actually live in two different places in your computer. As a result, in Python, it’s best to think of variables as pointing to the objects they’re associated with, rather than being those objects. [Reference](https://www.practicaldatascience.org/html/vars_v_objects.html)

* Simple variable can only hold one value (string, number, boolean etc). 

* Object can hold pairs of variables and values, also that object model can be used for another object just different values, and oop is based on that, using same code multiple times with diff value s without rewriting it.

In our code, the `pms5003` is the object name of the hardware sensor:
```
# Create an object representing our sensor
pms5003 = PMS5003()
```

### While True

The while loop in python is a way to run a code block until the condition returns true repeatedly. This part of the code indents which everything under this will apply to the while True loop.

```
while True:
    # Read the data from the sensor
    pms_reading = pms5003.read()

    # Access and print three specific pieces of data returned by the PM sensor
    print("PM 1.0: %d" % pms_reading.pm_ug_per_m3(1.0))
    print("PM 2.5: %d" % pms_reading.pm_ug_per_m3(2.5))
    print("PM 10.0: %d" % pms_reading.pm_ug_per_m3(10))
    print("")

    # Wait for one second before attempting to read from the sensor again
    sleep(1)
```

The flowchart of python "while" loop would look as follows:
[![image alt text](https://www.toolsqa.com/gallery/Python/2.flowchart%20of%20while%20loop%20in%20Python.png)]

### print
Here the sensor has a function to report the values it is collecting. The reading are micrograms per meters cubed: `ug per m3`. Which this is a concentration of particulate matter. Concentration is a mass (ug) per volume (m3) unit.

### Code expertise

It takes practice to figure out what code is already out there and how to connect it to your sensor or detector. 