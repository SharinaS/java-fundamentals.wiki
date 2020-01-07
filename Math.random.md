math.Random returns a double, per the docs. Check out [docs.oracle.com on Math](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html).
```
double rand = Math.random();
int year = (int) Math.ceil(rand * 2020);
System.out.println(String.format("The year is %d.", year));
if(isLucky(year)) {
  System.out.println("so lucky!");
} else {
  System.out.println("try again!");
```