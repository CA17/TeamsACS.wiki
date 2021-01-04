## API URL request parameter rules

- equal parameter

The parameter is written as equal[name]=value, the back-end match must be identical and the value of the name attribute is equal to value

- filter parameter

The parameter is written as filter[name]=value, the backend is fuzzy match, the name attribute value contains value, regular expressions are supported

- filterin parameter

The parameter is written as filter_in[name]=value, the backend is similar to sql "in mode" match.

- sort parameter

parameter is written as sort[name]=asc|desc, the back end of the name attribute to achieve sorting query