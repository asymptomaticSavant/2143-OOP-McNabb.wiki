    > **Virtual**
        - A keyword used to label methods in classes, to tell the compiler that the methods labeled are meant to be overloaded(overwritten) in an inheriting(child/derived) class.
 
        - Virtual methods are often shells (a declaration without any implementation), or basic/generic versions of a method's action; often they serve a similar function as the base case in a switch case (a catch-all when a higher-priority, more specific/relevant option is not found).
 
        - In the case that virtual methods are the aforementioned shells without any implementation, they are coined 'pure virtual' methods, which makes the class that contains them a pure virtual class; such a class cannot be called as an object, and can only be inherited by other classes.

        <details><summary>CODE</summary>
        <p>

        ```cpp
        bool myClass
        {
        	virtual int method()
            {
                //...
            }
        };

        ```

        </p>
        </details>