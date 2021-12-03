   > **Encapsulation**
        - One of the main concepts behind object-orientated programming. Concerned with code on an implementation-based level, it's the ideology of rolling/compacting relevant code together, often so the innards(the tedious, complicated bits) are concealed.
 
        - Often confused with abstraction, and to be sure, the distinction is unclear.
 
        - The most immediate example would be classes; Relevant information packaged together, while packing away its innards.
 
    > **Friends**
        - A keyword used to label two classes or methods so that any private-level innards are accessible between the two.
       
        - There are arguments that this breaks OOP; ignore them.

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