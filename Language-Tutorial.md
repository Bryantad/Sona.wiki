# Understand the building blocks

Run these examples with the Python compatibility CLI after Quick Start. Each block is a separate program: save one at a time as `practice.sona`, then `sona run practice.sona`.

## Names and values

```sona
let count = 1;
count = count + 1;
print(count);
```

Output: `2`. `let` declares the name; the next line replaces its value. `=` assigns; `==` compares. `const` declares a value user code should not change. Strings use quotes; numbers do not. `true`/`false` are yes/no values. `nil` represents absence. Declare a name before using it.

## Choose an action

```sona
let ready = true;
if ready {
    print("Ready");
} else {
    print("Not ready");
}
```

Output: `Ready`. Braces group instructions. Change `true` to `false` to take the alternative branch. For a choice that produces a value, see `when` in Language Reference.

## Repeat work

```sona
let total = 0;
for value in [1, 2, 3] {
    print(value);
    total = total + value;
}
print("Total: " + total);
```

Output: `1`, `2`, `3`, then `Total: 6`, each on its own line. A list groups values. The loop runs once per value. A `while` loop repeats while its condition is true; update the relevant values so it can end.

## Reuse instructions

```sona
func add(a, b) {
    return a + b;
};
print(add(2, 3));
```

Output: `5`. A function is named reusable instructions. Parameters `a` and `b` name its inputs; arguments `2` and `3` supply them. `return` gives the result back. Defining and calling a function are different actions.

## Group values

```sona
let values = [5, 10, 20];
let project = {"name": "Sona"};
print(project["name"]);
print(values[0]);
```

Output: `Sona`, then `5`. Lists use positions starting at **0**. Maps associate keys with values: `"name"` retrieves `"Sona"`.

## Use a library

```sona
import string;
print(string.upper("sona"));
```

Output: `SONA`. A module groups helpers; `import` makes it available; the dot selects `upper`. See [Standard Library](Standard-Library). Compatibility and Native module support differ.

## Try a project

Combine `let`, `+`, `if`, and `print` to calculate fruit quantities and print a message when the total exceeds ten. Test totals below, at, and above ten. Successful parsing alone cannot check intended behavior.

**Next:** [Learning and Examples](Learning-and-Examples) for checked practice, [Language Reference](Language-Reference) for syntax lookup.
