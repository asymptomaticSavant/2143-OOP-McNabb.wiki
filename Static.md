        - A keyword that is used to label variables or methods, so that across all instances of themselves, their contents remain the same; if a variable is declared static in a class, and any object changes the value of that variable, printing the variable from any other object would print the changed value.
        - What static actually does is record the labeled item in a memory separate from the stack.

<details><summary>CODE</summary>
<p>

        ```cpp
        bool myClass
        {
        	static int staticVariable  = 1;

        	return 1;  
        };

        ```

</p>
</details>