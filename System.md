# Piping
`>` will overwrite
`>>` will add to the file

# Man 
Reveals the manual for each command. Can run man anywhere you are in the terminal, since it's independent of any app. These are aka man pages. 
```$ man ___```
Example:
```man man```
Or
```man info```


# Command line flags
single dash means it treats each character individually

# Terminal Permissions - Chmod
Access information about permissions for files with:
```
ls -l
```
On the left hand side, there are three bits of information - rwx
r is user
w is group
x is others

Checkout the Wiki article: Chmod -- https://en.wikipedia.org/wiki/Chmod

Can Chmod a file to give specific permissions like this:
```
chmod 404 silly.txt
```
The above gives read only permissions.

```
echo "something in it" > silly.txt
```
this above command will fail, b/c it's read only permissions, so you can't add any text to it. 

To add information but not read it:
```
chmod 303 silly.txt
```
# Working with Files:
## Grep
Finds all the instances of Alice:
```
grep Alice alice.txt
```
## Get number of lines, words, characters:
```
wc alice.txt
```
We get 3708 29372 172950

### Find all the line counts for Alice:
```
grep Alice alice.txt | wc -l
```
We get 394 line counts

### sed and piping
Piping allows you to replace one thing with another.

sed is  powerful tool that transforms a bit of text into another bit of text. It's really only used for replacing one thing for another thing.

sed -e 's/ /\n/g' alice.txt | grep Alice | wc -l

### Find all the md files:
find . | grep \\.md 

### xargs
With piping, it's like it creates a virtual temporary file to the next thing. If we just want the file names to operate on, xargs allows us to do that. 


