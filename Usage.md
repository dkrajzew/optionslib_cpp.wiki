# Interface
The major interface to the options is the class "OptionCont".

I usually use a static instance of the class, and a method that fills it with options and calls the parsing method to fill them with the values given on the command line.

# Adding Options
An option is added to the OptionsCont using the "add" method:
```
 void add(char abbr, Option *option);
 void add(const std::string &name, Option *option);
 void add(const std::string &name, char abbr, Option *option);
```

Please notice that neither the full name nor the abbreviation contain the leading "--" or "-", respectively. One usually does not use an abbeviation only.

The option is a new built instance of one of:
* Option_Bool
* Option_Integer
* Option_Double
* Option_String

The OptionsCont will delete the instance on own deletion.

Each of these type-aware option, despite Option_Bool, can get a value which will be used as default. Please notice that Option_Bool's default is always false.

If you like to have more names for an option, e.g. --input-file, --input, and -f, you may additionally use the OptionsCont method "addSynonyme":
```
 myOptions.add("input-file", 'f', new Option_String());
 myOptions.add("input-file", "input");
```

# Retrieving Options

When asking for an option, I recommend to use the full name, so to ask for "help" and not for "?". "?" may be obvious, but simple characters have two disadvantages: a) you may get lost when having too many of them; b) when incrementally adding new options during development, it is often necessary to decide which one to abbreviate and which not. So the abbreviations change more often than the full names, requiring to adapt the code more often.


