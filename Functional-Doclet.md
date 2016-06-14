Standard Javadoc orders source by interfaces, classes, enums, exceptions and errors.  From the point of view of a user attempting to understand your code, this is not an optimal presentation.  There is no indication regarding which types are the primary types to start with.  Additionally, the divisions are arbitrary.  The difference between an interface and an abstract class can be very small.  Similarly, an enum can often have little difference from an non-enum class.  Dividing the code in this manner does not assist the reader.

This doclet modifies the standard doclet in the following manners:
* Allows the usage of a custom.core annotation to denote those types of primary interest to readers
* Divides the remaining types into just two categories, those types that are thrown (exceptions and errors) and those that are not (classes, interfaces, enums)
* Shows nested types as nested within their parent types
* Identifies interfaces, classes, and enums with icons.

![sample](https://github.com/seancfoley/Functional-Doclet-for-Javadoc/blob/master/Functional%20Doclet%20for%20Javadoc/sample.png)

Organizing the types in this manner provides a more functional perspective of the code.  Nested classes are functionally associated with their enclosing types.  The primary types of interest are clearly identified, and the remaining non-prinmary types are grouped together with throwable types separated.  Icons indicate interfaces, classes and enums rather than groupings.

