## JS whats the difference between var let const?


In JavaScript, `var`, `let`, and `const` are used to declare variables, but they have some key differences:

1. `var`: Variables declared with `var` are function-scoped or globally scoped, but not block-scoped. This means that `var` variables can be accessed and modified outside of the function in which they are defined. This can lead to potential bugs and unexpected behavior.

2. `let`: Variables declared with `let` are block-scoped, which means they are only accessible within the block they are defined in (such as a loop or an if statement). This helps to prevent bugs and unexpected behavior that can arise from using `var`.

3. `const`: Variables declared with `const` are also block-scoped like `let`, but they are also immutable. This means that once a value is assigned to a `const` variable, it cannot be changed or reassigned. This is useful when you want to ensure that a variable remains constant and does not change throughout your program.

In general, it is recommended to use `const` whenever possible to ensure immutability and prevent accidental reassignment of variables, and to use `let` for variables that need to be reassigned within a block scope. Avoid using `var` as it can lead to confusing and error-prone behavior.

