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


