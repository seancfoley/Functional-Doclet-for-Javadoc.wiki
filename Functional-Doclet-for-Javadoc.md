## Standard Javadoc
Standard Javadoc organizes types according to the categories: interfaces, classes, enums, exceptions and errors.  From the point of view of a user attempting to understand your code, this is not an optimal presentation.  Firstly, here is no indication regarding which types may be most important and should be examined first.  Additionally, the division between interfaces, classes, enums, exceptions and errors is somewhat arbitrary.  For instance, the difference between an interface and an abstract class can be small and meaningless.  Similarly, an enum can often have little difference from a non-enum class since an enum can have any number of fields and methods.  Grouping types in this manner is not functionally meaningful, which is what generally interests the reader.  

## Functional Doclet
This doclet modifies the standard doclet in the following manners:
* Allows the usage of a custom.core annotation to denote those types of primary interest to readers
* Divides the remaining types into just two categories, those types that are thrown (exceptions and errors) and those that are not (classes, interfaces, enums)
* Shows nested types as nested within their parent types
* Identifies interfaces, classes, and enums with icons.

![sample](https://github.com/seancfoley/Functional-Doclet-for-Javadoc/blob/master/Functional%20Doclet%20for%20Javadoc/sample.png)

Organizing the types in this manner provides a more functional perspective of the code.  The primary types of interest are clearly identified, and the remaining non-primary types are grouped together with only throwable types separated.  Nested classes are functionally associated with their enclosing types.  Icons are used to indicate interfaces, classes and enums, rather than groupings.

