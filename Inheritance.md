    > **Inheritance**
        - A way of structuring code; in which, one class 'inherits' another, giving it access to its innards.
 
        - Part of inheriting a class is declaring the level of access-- public, private, or protected, which alters what innards specifically it gets access to.
 
        - Inherited classes are referred to as base/parent classes, and inheritors are referred to as derived/children classes.
 
        - Inheritance is mainly done when one class is meant to be a more specific version of a base class (often defined as a is-a type relationship). For example, a base class of 'car', with a derived class of 'miata'; the parent class could have variables such as gas tank, mph, etc., which the child class could inherit, and modify to be more accurate to its specificity (a miata **is** a type of vehicle).
                
        <details><summary>CODE</summary>
        <p>
        ```cpp
        bool myClass
        {
        	//...

        	return 1;  
        };

        bool mySecondClass : public myClass 
        {
        	//...

        	return 1; 
        };
        ```

        </p>
        </details>