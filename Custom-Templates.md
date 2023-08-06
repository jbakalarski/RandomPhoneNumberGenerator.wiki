## How to make own custom template?
Make a new file in the directory called _RandomPhoneNumberGenerator/templates_. Edit it using instructions below. You will use functions that generate random numbers and defined numbers by you.

### Functions:
`{randint(a,b)}` - generate random integer higher than _a_ and lower than _b_ (e.g. `{randint(0,9)}` will generate number between 0 and 9)

### Examples:
`+1 (505) {randint(1,5)}{randint(2,3)}{randint(0,9)}-{randint(0,9)}{randint(0,9)}{randint(0,9)}{randint(0,9)}` will generate: <br>
**+1 (505)** 239-7851 <br>
**+1 (505)** 520-1492 <br>
**+1 (505)** 333-9120 <br>
etc.