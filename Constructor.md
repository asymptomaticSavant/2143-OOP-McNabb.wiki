    > **Constructor**
        - A special method in a class that automatically runs when the class is called. Has the same name as the class.
 
        - There can be multiple overloaded constructors. The 'default' constructor with no parameters runs automatically, others will run upon being supplied with the proper parameters when the class is declared as an object.

       <details><summary>CODE</summary> 
       <p>
        ```cpp
            bool myClass
            {
                myClass() //default constructor
                {
                    //...
                }

                myClass(int parameter1) //overloaded constructer
                {
                    //...
                }

	            return 1;
            };
        ```

        </p>
        </details>