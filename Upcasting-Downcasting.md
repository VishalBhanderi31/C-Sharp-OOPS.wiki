Agenda
 - Conversion from a derived class to a base class (Upcasting or Implicit)
 - Conversion from a base class to derived class (Downcasting - Explicit)
 - The **_as_** and _**is**_ keywords

`public class Shape`  
`{ `  
`} `  

`public class Circle : Shape  `  
`{  `  
`}  `  

`**Upcasting**  `  
`Circle circle = new Circle();  `  
`Shape  shape = circle;`  

`**Downcasting**`  
`Circle anotherCircle = (Circle)shape;`  
It throws an InvalidCastException


