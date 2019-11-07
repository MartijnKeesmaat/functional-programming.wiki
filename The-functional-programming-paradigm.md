# What is functional programming
Functional programming is a style of programming where solutions are simple, isolated functions, without any side effects outside of the function scope.

### It comes down to these three points
1. Isolated functions - there is no dependence on the state of the program, which includes global variables that are subject to change
2. Pure functions - the same input always gives the same output
3. Functions with limited side effects - any changes, or mutations, to the state of the program outside the function are carefully controlled

As Danny used in his presentation (example from FCC)
> INPUT -> PROCESS -> OUTPUT

## The death of for loops
What I notice when people talk about functional they are disgusted by for loops. For loops have become the new jQuery. ES6 provides us with a lot of array methods that are supposed to be better than for loops. The main pro of these methods is that they extend the functionality of for loops and make your code more readable. I don't think that for loops should be discarded in its entirety. The biggest benefit of a for loop is it's [speed](https://github.com/dg92/Performance-Analysis-JS). During my internship at [Superhero Cheesecake](https://superherocheesecake.com/) we primarily used for loops. We used for loops to animate high amounts of vices. Performance matters a lot with animation. Especially when you work 3D animations. Everything that can be optimized, should be optimized. This means using for loops over array methods.

## Mutability
During the FP course at FreeCodeCamp, you learn about how certain methods are more FP friendly.

### Map vs forEach
> Use map over forEach for modifying arrays

Remember that the map method is a way to iterate over each item in an array. It creates a new array (without changing the original one) after applying a callback function to every element.

### Slice vs Splice
> Use slice over splice since it doesn't mutate the source

The slice method returns a copy of certain elements of an array. It can take two arguments, the first gives the index of where to begin the slice, the second is the index for where to end the slice (and it's non-inclusive). If the arguments are not provided, the default is to start at the beginning of the array through the end, which is an easy way to make a copy of the entire array. The slice method does not mutate the original array, but returns a new one.

### Concat vs Push
> Use concat over push since it doesn't mutate the source

Concatenation means to join items end to end. JavaScript offers the concat method for both strings and arrays that work in the same way. For arrays, the method is called on one, then another array is provided as the argument to concat, which is added to the end of the first array. It returns a new array and does not mutate either of the original arrays. Here's an example:

```
    [1, 2, 3].concat([4, 5, 6]);
    // Returns a new array [1, 2, 3, 4, 5, 6]

    var arr = [1, 2, 3];
    arr.push([4, 5, 6]);
    // arr is changed to [1, 2, 3, [4, 5, 6]]
    // Not the functional programming way
```

## Chaining
```
function getRating(watchList){
  // Add your code below this line
  const moviesFound =   watchList.filter(i => i.Director = "Christopher Nolan");
  const averageRating = watchList
    .filter(i => i.Director = "Christopher Nolan")
    .map(i => parseInt(i.imdbRating))
    .reduce((a, b) => (a + b)) / moviesFound.length;
  
  // Add your code above this line
  return averageRating;
}
```

## Currying
The arity of a function is the number of arguments it requires. Currying a function means to convert a function of N arity into N functions of arity 1.

In other words, it restructures a function so it takes one argument, then returns another function that takes the next argument, and so on.

This is useful in your program if you can't supply all the arguments to a function at one time. You can save each function call into a variable, which will hold the returned function reference that takes the next argument when it's available. Here's an example using the curried function in the example above:


# What makes Javascript functional
# What are the alternatives to functional