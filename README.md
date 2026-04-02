# forEach()
Perform side effects like logging elements
const number =[
    1,2,3
];
number.forEach(n=> console.log(n))

# map()
Create a new array by transforming elements
const nums=[123]
let doubled =nums.map(n=> n  *2)
console.log(doubled); transforming elements

# indexOf ()
Finding an element's position based on a value
const numbers =[10,20,30,40,50]
const position = numbers.indexOf(20)
console.log(position); 

# find ()
Finding the first element that matches a condition
const number = [0,1,2,3,4,5,6,7,8,9,10]
const find = number.find(n => n>2) 
console.log(find);

# filter()
Select a subject of elements based on a condition
const number = [1,2,3,4,5]
const filter =number.filter(n=> n>2)
console.log(filter);