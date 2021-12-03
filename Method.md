 > **Method**
        - Also known as a function, an individual code block in a class that is meant to be called upon to execute a specific function (non-code/general definition) or return a specific value.
 
        - The first part of a function is labeling it's return value, which can be either 'void', or a variable type such as bool or int. This specifies what the function returns when called-- either nothing or the given variable type respectively.
 
        - The last part of a function is the parameters-- a list of variable types that is what is passed into the method when called.
 
        - See overloading; it's an important aspect. Also see constructor, a special type of method.

        <details><summary>CODE</summary>
        <p>

        ```cpp
        bool myClass
        {
        	int method()
            {
                return 1;
            }

            char function(int paramter1, int parameter2)
            {
                return 'a';
            }

        	return 1;  
        };

        int main()
        {
            myClass objectOfMyClass;

            int temp = objectOfMyClass.method();
            char temp2 = objectOfMyClass.function(2,7);

            return 0;
        }

        ```

        </p>
        </details>