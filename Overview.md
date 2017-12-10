# Nylo's Overview.

AKA, Nylo ASAP.

### 0) Hello world 

Brackets are optional if there is only one argument and no symbols.

    print 'Hello world!'

### 1) Fuck "=". Use ":" instead to assign. 

    answer: 42

### 2) Specify types or I'm killing kittens.

    int answer: 42
    list int answers: [7,8]

### 3) Also specify conditions when you can (I still have those kittens)

    list[len()<10] int[>4] c: [2, 1, 0, 3]

### 4) Curly Brackets mean Functions - not Dictionaries. Get over it.

Also, "|" separates arguments and code.

    {x | x + 1} 

### 5) Specify types in functions or I'm killing other kittens.

    {int n | n + 1}

### 6) Functions are also classes (just usually without code)

    point: {int x, y}

### 7) Make istances like this

    point c: 1, 2

or like this if you have to

    c: point(1, 2)

### 8) Dictionaries are like this

    dict words: ['ass': 'hole', 'answer': 42]

### 9) Call classes with functions (it makes sense)

    forever {print('hi')}
    (3=2) {print('math is brokes')}
    3 {print('write this 3 times')}
    [1,2,3] {x|print(x)}

### 10) Use indentation, it's cool

    sum_two_numbers:
        int a, b | a+b

    2
        print 'repeat this 2 times' 

    hunger > 10
        eat()

    forever
        print 'just wait, op is gonna deliver'

### 11) So many other amazing things

Check [the more advanced documentation](https://github.com/veggero/nylo/wiki/Quick-Deep-Documentation) to learn about all of the amazing things Nylo can do.