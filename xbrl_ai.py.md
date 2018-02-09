## The xbrl_ai.py is the main package of this project.

The package contains 2 functions:
1. xbrlinstance_to_dict
2. xbrldict_to_xbrl_54
#

### xbrlinstance_to_dict (function)
The purpose of this is to take any annual report in XBRL-format and turn it into a [python data dictionary](https://www.tutorialspoint.com/python/python_dictionary.htm).

The function has been tested on:
* DK-GAAP: Danish Annual Reports
* DK-IFRS: Danish IFRS Reports with extension
* German GAAP: German Annual Reports

### xbrldict_to_xbrl_54 (function)
The purpose of this is to take any output from xbrlinstance_to_dict and turn it into a data dictiionary in the 5-4 format.

The 5 keys are:
* XBRL-concept extented with members from typed- og explicit dimension
* Start date (or None)
* End date or instant date
* identifier from typed dimension(s) - if any
* Unit or language code

The 4 dataparts are:
* Value
* Precision
* unit or Language
* List of dimensions - if any
