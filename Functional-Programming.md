## Functioneel programming volgens Wikipedia
> In computer science, functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data. It is a declarative programming paradigm in that programming is done with expressions or declarations[1] instead of statements. In functional code, the output value of a function depends only on its arguments, so calling a function with the same value for an argument always produces the same result. This is in contrast to imperative programming where, in addition to a function's arguments, global program state can affect a function's resulting value. Eliminating side effects, that is, changes in state that do not depend on the function inputs, can make understanding a program easier, which is one of the key motivations for the development of functional programming. - [Wikipedia](https://en.wikipedia.org/wiki/Functional_programming)

### Code voorbeeld van wikipedia
Wikipedia geeft ook een code voorbeeld van een high order function
```javascript
function calculate (parameter) {
    return tip = 0.15 * parameter
}
console.log(calculate(150));
// 22.5
```

# Maar wat is het in mijn ogen?
Functioneel programeren is programmeren op een manier waarbij elke functie een herbruikbare functie heeft. Op moment dat je een average wil berekenen kun je dit doen door een berekening in een functie te plaatsen of een globale functie te schrijven die je telkens kan gebruiken. Door gebruik van high order functions kun je dus allerlij functies aanroepen door in de return telkens een andere functie aan te roepen met de bewerkte data uit de huidige functie.  
  
 Hoe ik dit heb toegepast is te lezen op: [Cleaning Data](https://github.com/Wiebsonice/functional-programming/wiki/Cleaning-data-v1), of in de vernieuwde [Cleaning data v2](https://github.com/Wiebsonice/functional-programming/wiki/Cleaning-data-v2) documentatie.

