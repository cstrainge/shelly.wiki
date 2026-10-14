# Quick start

Use `shelly` in a terminal, or save a program as `hello.shy` and run
`shelly hello.shy`. The standard library is bundled with the executable.

## Values and a function

A trip planner can keep distance and price numeric until it needs to display them:

<!-- example: QUICK-FARE -->
```shy
fn fare($kilometers: Float, $price: Float): Float
{
    $kilometers * $price
}
let $cost: Float = fare 8 1.5
echo "Estimated fare: ${cost}"
```

```text
Estimated fare: 12.0
```


The Integer `8` widens to Float because the parameter requires it. Strings do not
silently become numbers. Function results are values; printed output is a separate
channel.

## Work through several values

<!-- example: QUICK-PIPE -->
```shy
fn discount($price: Integer): Integer { $price - 5 }
let $prices: [Integer]
[25, 40, 60] | discount | $prices
echo $prices...
```

```text
20 35 55
```


The function receives each item automatically because no explicit arguments were
written in that stage. [Pipelines](Pipelines) also support explicit `$` placement.

## Use a command

External programs are called in the usual shell style:

```sh
git status
cargo build --locked
```

Arguments such as `status` and `build` are literal words. Parentheses request a
nested call. Assigning a process returns its status; use redirection when you
want its output:

<!-- example: QUICK-CAPTURE -->
```shy
let $message: String
let $status = /usr/bin/printf "ready\n" -> $message
echo $message.trim $status
```

```text
ready ExecResult(0)
```


## Build a small model

<!-- example: QUICK-MODEL -->
```shy
struct Parcel { pub label: String, pub weight: Float }
fn Parcel::shipping(): Float { $self.weight * 2.5 }
let $parcel = Parcel(label: "books", weight: 4)
echo $parcel.label $parcel.shipping
```

```text
books 10.0
```


Move reusable definitions into a module and mark its interface with `pub`.
[Modules](Modules) shows a two-file program.

---

Related: [Language basics](Language-Basics) · [Pipelines](Pipelines) · [Modules](Modules)
