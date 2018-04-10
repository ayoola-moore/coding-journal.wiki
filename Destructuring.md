1. Destructuring applies to both arrays and objects. With Object more easily destructured especially in nesting
2. When Destructuring an Object, the Object key is either assigned as it's variable name or reassigned to another variable
3. In the case of an array, variable names are used at the exact array index we need to refer too. And spaces separated by a comma (,) for index we intend to skip
4. Destructuring follows the structure we intend to destruct.
5.  While it possible to reassign an object key; once a key has been assigned in the case of an index, such key can't be reassigned while destructuring 
6. For deeper nested involving a combination of objects and array, It's a good practice to simply assign and yet destructure further from the variable.
7. Destructuring nested objects can go really deep, however, keep your code clean

- use cases are from in for...of , functions, etc. 