# Creating the PyProperties Module
PyProperties is an object that allows you to continuously interact with its data objects until it's time to save them. It reads the existing saved data once, you use it and update it as necessary, then tell it to save when you are done. For this reason you'll want to create the object as part of your setup code. To create an instance, use:

```
pyproperties = PyProperties()
```

If your program includes multiple submodules and you want submodule to have a separate PyProperties save file, you can specify which file you want to use by passing the path to that file as a parameter:

```
pyproperties = PyProperties("./submodule_name/")
```

If the file does not exist, don't worry. You can still use PyProperties normally and the save file will be created later, so you don't have to go create a template.

# Creating/Saving a Property
Creating and overwriting a property are done exactly the same way. If a property does not yet exist, PyProperties goes ahead and creates an instance of it it. To create a new property or update an existing property, simply name the property, and set the value:

```
pyproperties.My_Property = "save this data"
```

# Getting a Saved Property
To get the data, name the property, and the value is returned:

```
print(pyproperties.My_Property)
```

The output will look like:

```
"save this data"
```
# Saving the Properties
Properties are not written to a file until the write method is called by your program. Reading/Writing to the file is not necessary except at the initialization and closing of the file. This means the **write_properties()** function goes at the end of you code or in a destructor. To save the properties, use:

```
pyproperties.write_properties()
```

# The .properties.toml Format
The format of the file will look like:

```
[Properties]
saved_data = "save this data"
last_saved_file = "saved_file.txt"
last_calculated_value = "1209234812038432"
user_favorite_color = "fuschia"
```