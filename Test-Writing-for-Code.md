## Files to write in
Tests get written in LibraryTest.java

Method gets written in Library.java

## Example
### Within LibraryTest.java file
We specify which test to run by putting @Test just above the method
```
    public void testLongString() {
    Library.LongString(new String[]{"a", "abcd", "ab"});
    assertEquals( 
        message: "in this array, abcd should be the longest string", 
        expected: "abcd", "ab",
        Library.longString(new String[]{"a", "abcd", "ab"})
    );
}
```