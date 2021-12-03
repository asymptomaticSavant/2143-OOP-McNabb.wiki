    > **Friends**
        - A keyword used to label two classes or methods so that any private-level innards are accessible between the two.
       
        - There are arguments that this breaks OOP; ignore them.

        <details><summary>CODE</summary>
        <p>
        ```cpp
        bool myClass
        {
        	friend class mySecondClass;

        	return 1;  
        };

        bool mySecondClass
        {
        	//...

        	return 1; 
        };
        ```

        </p>
        </details>