### Class names
Class names should be **camel-case** with a leading **capital**: `MyClass`
### Method names
Method names should be **camel-case**: `myAmazingMethod`
### Variable names
Variable names should be **camel-case**: `myLocalVariable`
### Field names
Field names should be **camel-case** with a leading **underscore**: `_myFieldVariable`
### Constant names
Constant names should be **all capital letters** separating words with **underscores**: `THIS_IS_A_CONSTANT`
### Test class names
Test class names should be **camel-case** with a leading **capital**, ending with **Test**: `MyClassTest`
### Test case names
Test case names should follow the following template: **method_condition_expecation**

If I want to test the **divide** method in **MyClass**, I could name my test cases as the following
* `divide_twoPositiveNumbers_expectsCorrectResult`
* `divide_twoNegativeNumbers_expectsCorrectPositiveResult`
* `divide_byZero_expectsException`

This allows for someone reading your code to just read your test name and know exactly what this test should be testing!

### Example Java class
```java
public class MyAwesomeJavaClass {
    private String THIS_IS_A_CONSTANT = "an example constant";
    private String _myFieldVariable = "an example field (global) variable";

    public MyAwesomeJavaClass(String someAttribute) {
        _myFieldVariable = someAttribute;
    }

    public int myAmazingMethod {
        int myLocalVariable = 0;
    }
}
```