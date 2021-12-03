  > **Instance Variable**
        - A member variable that has a separate instance (copy) for every separate object of the class it exists within.

        <details><summary>CODE</summary>
        <p>
        ```cpp
        bool myClass
        {
            public:
        	int instanceVariable = 0;

        	return 1;  
        };

        int main()
        {
        	myClass objectOfMyClass;
            myClass object2OfMyClass;

            objectOfMyClass.instanceVariable = 1;
            objectOfMyClass.instanceVariable = 2;

        	return 0; 
        };
        ```

        </p>
        </details>