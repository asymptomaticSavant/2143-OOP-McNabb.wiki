  > **Multiple Inheritance**
        - The act of inheriting from multiple classes in the same n^th class.
 
        - Can lead to priority issues, issues of calling the same class more than once, and general confusion (see the diamond problem for a notable example of multiple inheritance layout that leads to issues).

        <details><summary>CODE</summary>
        <p>

        ```cpp
        bool myClass
        {
        	//...

        	return 1;  
        };

         bool mySecondClass
        {
        	//...

        	return 1;  
        };

        bool myThirdClass : public myClass : public mySecondClass
        {
        	//...

        	return 1; 
        };
        ```

        </p>
        </details>