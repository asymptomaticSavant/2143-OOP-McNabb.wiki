   > **Class Variable**
        - A variable/data member that's declared in a class, at a class level (aka, not in a smaller scope such as a for-loop).
 
        - Can be at a private, public, or protected level of access.
 
        - Can be labeled with the static keyword so that across all object declarations of a class, the contents of the class
        variable would remain the same.

        - Also known as class members or class instances.
                <details><summary>CODE</summary>
        <p>


        ```r
            bool myClass
            {
                int classVariable = 1;

	            return 1;
            };
        ```

        </p>
        </details>
 
    > **Composition**
        - A way of structuring code, most easily defined in contrast to inheritance, another way to structure code.
        Objects and classes can be composed of other objects and classes; often described as a has-a relationship, where inheritance would be defined as a is-a relationship.
 
        - Composition is implemented by declaring objects in another class.
 
        - An example would be a deck of cards-- a deck **has** cards inside of it, aka is made of cards, instead of *being* a card, which would have made it more suited to an inheritance-based organization.
 
    > **Constructor**
        - A special method in a class that automatically runs when the class is called. Has the same name as the class.
 
        - There can be multiple overloaded constructors. The 'default' constructor with no parameters runs automatically, others will run upon being supplied with the proper parameters when the class is declared as an object.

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
 