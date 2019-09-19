# String formatting: 
* %d means insert a number at that spot
* %s means insert a String at that spot
`String strName=String.format("High: %d\nLow: %d\n", high, low);`

### Consider adding new line escape character at beginning of new line, versus end of prior line. 
This prevents a trailing new line causing errors
`String strName=String.format("High: %dLow: %d\n", high, low);`

# Strings are immutable 
* Once you create a string, it can never be changed. 

### Plus Equals
* The command "+=" on a string makes Java copy character by character over to make a new string in memory. So, within a loop, there is a ton of memory potentially taken up. Big O says it takes n work, which gives a big O of n^2. 