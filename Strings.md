# String formatting: 
* %d means insert a number at that spot
* %s means insert a String at that spot
`String strName=String.format("High: %d\nLow: %d\n", high, low);`

### Consider adding new line escape character at beginning of new line, versus end of prior line. 
This prevents a trailing new line causing errors

# Strings are immutable 
* Once you create a string, it can never be changed. 

## Plus Equals, Concatenation and Building 
* The command "+=" on a string makes Java copy character by character over to make a new string in memory. So, within a loop, there is a ton of memory potentially taken up. Big O says it takes n work, which gives a big O of n^2. 
* Instead of concatenating, use a String Builder or String Buffer instead. "Would you like to convert to a String Builder?," IntelliJ says. 
* It collects all the strings that you want to ultimately concat together, and then at the end, builds the final string. 
`tempNotSeen.append(String.format("\nNever saw Temperatures");`

# Iterating through a string
## str.charAt(i)
Write a for loop, that states to continue until i is < string length. Write string length like so:
```
str.length()
```
The for loop looks like this:
```
for(int i = 0; i < string.length(); i++){}
```
Now, you can use str.charAt(i) to check the value of i against various situations. Note, though, that the value of i will be referred to with single quotes, not double quotes as is typical in Java, because each string element is being referred to as a Character. 
```
if(str.charAt(i) == 'x') {}
```

# String Substring()
