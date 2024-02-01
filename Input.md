# Input

Enter **[calcium.js.org](https://calcium.js.org)**, then you can see a large blank space in the right top corner of the whole page. And this is the input box.

We can click the buttons below the input box to enter numbers, operators or symbols. Each button has two symbols: One is for displaying, another is for inputting. For example, when we click on `log_2 a` button, though it has an `a` on the button, we won't really input the `a` exactly. Instead, we input `log_2(...)` as a function.

Take a look into the file [`src/components/general/Input.tsx`](https://github.com/nocpiun/calcium/blob/main/src/components/general/Input.tsx), we can see the button components has `symbol` and `inputValue` props. `symbol` is for displaying, `inputValue` is for inputting.

```tsx
<InputButton symbol="\log_2{a}" inputValue="\log_2(" grow={1}/>
```

## Display

Every time we click on a button, the system will input the specified symbol into the large input box. And then, the input box will generate a new `<span>` container to contain each symbols. Open the devtools, we can see:

![image](https://github.com/nocpiun/calcium/assets/50199130/004f0959-52f0-4bd5-9551-d59c9045adb6)

If you input a function, like `sin(...)`, what will happen to the input box?

![image](https://github.com/nocpiun/calcium/assets/50199130/923b392d-2180-4fe9-95ce-e42402ccc53a)

As you can see, the `sin(` became a whole instead of some separate symbols. This is because the compiler is not able to read the function name by some separate words. It can only read the name with the words together.

## Variable

When we type something like `a=5`, it creates a new variable `a` whose value is `5`. The list of variable values can be queried in the variable dialog.