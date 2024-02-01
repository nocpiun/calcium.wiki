# Resolve

## Raw Text

When we finished inputting a formula, then pressed "Enter", the input box will generate a string storing the formula based on the inputted content.

For example, we input

$$3(8+5)-2\sin\frac{\pi}{6}$$

![image](https://github.com/nocpiun/calcium/assets/50199130/2fa22daf-cc0a-49de-8143-9eca1962849d)

Then it'll generate

```
3 × ( 8 + 5 ) - 2 \sin( \pi / 6 )
```

which is splitted by space.

We name it "raw text".

## Tokenize

The so-called _**Resolving**_ actually means the tokenizing process. After generating the raw text, the input box will send it to the compiler to do tokenizing.

### What is token?

You can imagine a tree. The tree is the tokenized formula, and every branch of the tree is a token. In other words, dozens of tokens can make a formula.

We have some types of token, and you can go to the file [`src/compiler/token/Token.ts`](https://github.com/nocpiun/calcium/blob/main/src/compiler/token/Token.ts) to have a look:

```tsx
export enum TokenType {
    ROOT, NUMBER, OPERATOR, BRACKET, ABS, FUNCTION, SIGMA, INT, PROD, VARIABLE
}
```

- **Root Token**
- **Number Token**
- **Operator Token**
- **Bracket Token**
- **Absolute Value Token**
- **Function Token**
- **Sum Token**
- **Product Token**
- **Variable Token**

Then we can know, each token tells the compiler which role the element the token represents plays in the formula. And it'll become easier for compiler to calculate it.

### How does it look like inside tokens?

For example, a number token looks like:

```js
{
    type: "number",
    value: 123,
    float: false,
    numberSys: "dec"
}
```

or a bracket token:

```js
{
    type: "bracket",
    children: [
        {
            type: "number",
            value: 1,
            float: false,
            numberSys: "dec"
        },
        // ... (more children)
    ],
    factorial: false
}
```

As you can see, the tokens are _nestable_. And this is why I say the tokens are like a tree.

### How does the compiler do tokenizing?

First, the compiler will transform the raw text into an array, then iterate through it. When traversing the array, the compiler will identify each parts of the formula, create token and write the details of the part into the token.

For instance, see the formula:

$$35(8-(26+7)+\tan\frac{\pi}{4})-20$$

It will be transformed into:

```js
{
    type: "root",
    children: [
        {
            type: "number",
            value: 35,
            float: false,
            numberSys: "dec"
        },
        {
            type: "operator",
            value: "×",
            isFirst: false
        },
        {
            type: "bracket",
            children: [
                {
                    type: "number",
                    value: 8,
                    float: false,
                    numberSys: "dec"
                },
                {
                    type: "operator",
                    value: "-",
                    isFirst: false
                },
                {
                    type: "bracket",
                    children: [
                        {
                            type: "number",
                            value: 26,
                            float: false,
                            numberSys: "dec"
                        },
                        {
                            type: "operator",
                            value: "+",
                            isFirst: false
                        },
                        {
                            type: "number",
                            value: 7,
                            float: false,
                            numberSys: "dec"
                        }
                    ],
                    factorial: false
                },
                {
                    type: "operator",
                    value: "+",
                    isFirst: false
                },
                {
                    type: "function",
                    func: (x) => Math.tan(x),
                    param: [
                        {
                            type: "root",
                            children: [
                                {
                                    type: "number",
                                    value: 3.141592653589793,
                                    float: true,
                                    numberSys: "dec"
                                },
                                {
                                    type: "operator",
                                    value: "/",
                                    isFirst: false
                                },
                                {
                                    type: "number",
                                    value: 4,
                                    float: false,
                                    numberSys: "dec"
                                }
                            ]
                        }
                    ]
                }
            ],
            factorial: false
        },
        {
            type: "operator",
            value: "-",
            isFirst: false
        },
        {
            type: "number",
            value: 20,
            float: false,
            numberSys: "dec"
        }
    ]
}
```