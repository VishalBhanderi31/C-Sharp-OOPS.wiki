- Modifying an implementation of an inherited method. In inheritance, When we want to modify an implementation the method that we inherited from the base class. Maybe this implementation which define in base class does not apply to derived class.

For example,

`public class Shape`  
`{`  
`    ##//It has some property like Height, Width, etc.`    
`.       public void Draw()    `  
`.       {  `  
`.       } `     
`}`  

`public class Circle : Shape`  
`{ `  
  
`}`  

`public class Image : Shape`  
`{`  
  
`}` 

`Why is there need of Method Overriding,`  

`public class BaseParentSuper`  
`{`  
`####    public void Display()`  
`####    { Console.WriteLine("Execute BaseParentSuper");} `  
`}`  
  
`public class DerivedChildSub`  
`{`  
`####    public void Display()`  
`####    { Console.WriteLine("Execute DerivedChildSub");} `  
`}`  
  
`public class Demo`  
`{`  
`####public static void Main()`  
`####{`  
`####    BaseParentSuper base = new BaseParentSuper();`  
`####    base.Display()`  
`####    base = new DerivedChildSub();`  
`####    base.Display()`  
`####}`  
`}`    

