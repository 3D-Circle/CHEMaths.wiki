# Functions

This section describes the various chemistry related functions used in CHEMaths.


#### `mr_calc(dict_in)`:
Calculate relative formula mass for dictionary input processed by function process_formula

###### Input:
 - `dict_in` (`dict`): composition dict (ie `{'H':2, 'O':1}`)

###### Output:
Molar mass (`int`): molar mass of input molecule

#### `percentage_calc(element, dict_in)`:
Calculate the percentage by mass of an element in the compound

###### Input:
 - `element` (`str`): single element (ie 'Al', 'H')
 - `dict_in` (`dict`): composition dict

###### Output:
Mass percentage (`float`): percentage of element mass inside molecule