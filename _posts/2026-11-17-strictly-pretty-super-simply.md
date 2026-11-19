---
title: "Strictly Pretty, Super Simply"
date: 2026-11-17
permalink: /posts/2026/11/strictly-pretty-super-simply/
---

If you've ever programmed in a language like Java, you may have noticed that it is entirely possible to write every single program in a single line. 
```java
public class HelloWorld { public static void main(String[] args) { int x = 5; System.out.println(x + 10); } }
```
For first-time programmers, this may be a good source of amusement when they brag to their friends that they can solve a problem "in one line of code," but in general, it is much more practical to format the code in a way that is actually readable at first glance. So then you reach for that handy "Format Document" button in your favorite IDE, and it magically produces something much nicer on the eyes:
```java
public class HelloWorld {
    public static void main(String[] args) {
        int x = 5;
        System.out.println(x + 10);
    }
}
```

But how does this actually work? This problem of presenting structured text in a coherent and comprehensible way is called pretty printing. I've recently spent some time learning about these pretty printers, and so this post is my attempt to repackage the core concepts of pretty printing and present it in a digestible way. The content is based on Wadler's ["A prettier printer"](https://homepages.inf.ed.ac.uk/wadler/papers/prettier/prettier.pdf) and Lindig's ["Strictly Pretty"](https://lindig.github.io/papers/strictly-pretty-2000.pdf).


## A motivating example

Suppose we have the following nested value (which looks a bit like JSON). This example is relatively simple, with minimal nesting. As such, we can display the entire value in a single line without losing clarity.
```
server { host = "localhost", retry = policy(3, exponential) }
```

But what if we decided we wanted this to all fit within 40 columns? A first attempt might try to treat the code like a paragraph of text: once we hit the character limit, move the next word to start on a new line.
```
server { host = "localhost", retry =
policy(3, exponential) }
```

This certainly stays within the 40-column limit, but it splits `retry =` from its value and it obscures the the hierarchy from `server` -> `host`, `retry`. Alternatively, a pretty printer could produce the following while still respecting the 40-column limit:
```
server {
  host = "localhost",
  retry = policy(3, exponential)
}
```

With 30 columns, naive word wrapping gives us the following:
```
server { host = "localhost",
retry = policy(3, exponential)
}
```

While the pretty version clearly displays the nesting structure:
```
server {
  host = "localhost",
  retry = policy(
    3,
    exponential
  )
}
```

## Implementation

Let's begin looking at how to implement such a pretty printer. This guide uses OCaml, but I will strive to make it understandable to the general programmer that hasn't had experience with some of the stranger syntax of functional programming languages.

We must first define a data structure to capture the text we are trying to pretty print. To do this, we will use a OCaml "variant type." For those with experience in C++, its closest analog would probably be a tagged union. In short, it is a convenient way to represent data that can take one of many forms. So to represent a piece of text, we will create a variant type called `doc` (document) with 5 basic types.
```ocaml
type doc =
  | Text of string      (* represents a raw piece of text (ex. "hello") *)
  | Line of string      (* a separator, either a line break or a space *)
  | Cat of doc * doc    (* concatenation of two documents *)
  | Nest of int * doc   (* nested expression (ex. body of a loop), represented by (indent size, doc) *)
  | Group of doc
```

In this variant type, each *constructor* (e.g. `Text`) is paired with a type (e.g. `string`). An important thing to notice is that this type references itself in some constructors. This natively gives us the power to express the structure of more complex, nested data. For example, `Cat` takes two documents (in OCaml, the star is how the type of a tuple is represented). With this, if we have two separate `doc` objects, we can concatenate them and represent them with a single `doc` using the `Cat` constructor.

Let's now look at our examples from earlier:
```
server { host = "localhost", retry = policy(3, exponential) }

server {
  host = "localhost",
  retry = policy(
    3,
    exponential
  )
}
```
When pretty printing, we want to avoid breaking the text in ways that make the code harder to understand. Considering this, there are a couple natural points at which to break. In the example, we break after the opening curly bracket of server, break successively listed elements, and break the arguments passed into `policy`. Looking at the corresponding flat, one-line version, you may notice that some of these breaks are printed as spaces, while some are not (there is no space between `policy(` and its arguments.). This is why we defined the constructor `Line` with type `string`. Each `Line` represents some sort of separator that we may break the text at. However, it is useful to distinguish between how each `Line` is presented when printed flat. To do this, we will hold the "flat representation" inside the `string` attached to each `Line`. Naturally, this gives us two types of separators, one that presents as whitespace in a flat representation (`line`) and one that presents as nothing when flattened (`softline`):
```ocaml
let line = Line " "
let softline = Line ""
```

While we're at it, we may as well define a couple helper functions to help in constructing objects of type `doc`. `Group d` tries to keep an entire group (including nested groups) flat. If that is not possible, then its own separators become new lines and any nested groups make their own decisions. `Nest (n, d)` adds `n` spaces to the indentation used after line breaks.
```ocaml
let text s = Text s            (* ex. text "hello!" gives us a doc containing "hello!" *)
let ( ^^ ) a b = Cat (a, b)    (* This just defines an infix operator we can use for convenient 
                                  concatenation (ex. (text "abc") ^^ (text "def")) *)
let nest n d = Nest (n, d)      
let group d = Group d
```

With these functions, we can now fully represent our text using a `doc` type:
```ocaml
let policy =
  group (
    text "policy("
    ^^ nest 2 (
         softline
         ^^ text "3,"
         ^^ line
         ^^ text "exponential"
       )
    ^^ softline
    ^^ text ")"
  )

let server =
  group (
    text "server {"
    ^^ nest 2 (
         line
         ^^ text {|host = "localhost",|}
         ^^ line
         ^^ text "retry = "
         ^^ policy
       )
    ^^ line
    ^^ text "}"
  )
```

With this defined, we can now get into the actual algorithm. The core problem of pretty printing is, for each separator, deciding whether we should break or continue printing on the same line. Let's make a type to represent this:
```ocaml
type mode =
  | Flat
  | Break
```

Every element in a document will either be part of a flat or broken group, so we can use `mode` to distinguish the two. To decide whether a document should be printed flat or broken, we'll create a function called `fits` that determines whether the given document will fit on the remaining `width` of the line. To do this, we will use pattern-matching, a core feature of OCaml. Earlier, when we defined the type of `doc`, we listed 5 different 'forms' the data could take. Thus when we are writing this function, we need to make sure we handle the 5 different cases we might encounter. And don't worry, one of the best parts of the OCaml compiler is that it will warn you if you don't match every possible case. When writing this function, there are actually two extra quantities that we want to keep track of, and that is the current indentation and the mode. To do this, we see that the function below actually processes triples of the form `(indent, mode, doc)` instead of the doc by itself. For reasons we will see later, the function takes a list of these triples, which is why we see the `::` operator appear. This matches the first element of the list while leaving everything else in `rest`. This gives us the following pattern-matching statement, to which we will add logic as we go:
```ocaml
let rec fits width = function
  | _ when width < 0 -> false (* a negative width means nothing can fit *)
  | [] -> true (* if there's nothing to fit, then it fits *)
  | (indent, mode, Text str) :: rest -> (* TODO *)
  | (indent, mode, Cat (doc1, doc2)) :: rest -> (* TODO *)
  | (indent, mode, Line sep) :: rest -> (* TODO *)
  | (indent, mode, Nest (i, doc)) :: rest -> (* TODO *)
  | (indent, mode, Group doc) :: rest -> (* TODO *)
```

To decide what we should do in each case, let's use the explicit construction of our server example from above.
```ocaml
let server = Group (Cat (Text "server {", Cat (Nest (2, Cat (Line " ", Cat (Text {|host = "localhost",|}, Cat (Line " ", Cat (Text "retry = ", Group (Cat (Text "policy(", Cat (Nest (2, Cat (Line "", Cat (Text "3,", Cat (Line " ", Text "exponential")))), Cat (Line "", Text ")"))))))))), Cat (Line " ", Text "}"))))
```

At first, this looks like a lot to take in, but the key observation to make is that we only need to process the outermost layer at any given step. Because of this, we can simplify `server` into a `Group` that holds a single `doc`, ignoring what lies within.
```ocaml
let server = Group (...)
```

At this point, we will also construct the triple of the format defined earlier. Since this is the beginning of the doc, we'll start with an indentation level of 0 and first try to lay the group out flat.
```ocaml
(0, Flat, Group (...))
```

With this reduction, we're now left with a much simpler question: how do we know if a `Group` fits in the remaining width of the line? The answer: a group will fit if its flat representation fits within the remaining width. In OCaml, this gives us a case with a recursive call that explicitly tries to lay the group flat:
```ocaml
(indent, mode, Group doc) :: rest -> fits width ((indent, Flat, doc) :: rest)
```
Applying this rule transforms our triple:
```ocaml
(0, Flat, ...)

(* Expanding ... into another level: *)
(0, Flat, Cat (doc1, doc2))
```

Here we see that the next layer is `Cat`, which always represents a concatenation of two documents. To check if the concatenation of documents fits, we can separate them into individual documents and check if they fit sequentially. Here, our triple actually splits in two, so you can see why `fits` must take a list of triples rather than a single argument:
```ocaml
(indent, mode, Cat (doc1, doc2)) :: rest -> fits width ((indent, mode, doc1) :: (indent, mode, doc2) :: rest)

(* Applying to the triple *)
[(0, Flat, doc1) ; (0, Flat, doc2)]


(* Expanding doc1 and doc2 *)
[(0, Flat, Text "server {") ; (0, Flat, Cat (...))]
```

Here we look at the first triple containing just `Text`. This can't be reduced further, so checking for fit just means placing the string on the current line, adjusting the remaining width, and then checking whether the following triples will fit:
```ocaml
(indent, mode, Text str) :: rest -> fits (width - String.length str) rest

(* Applying to the list removes the first element and updates width *)
[(0, Flat, Cat (...))]      (* width now is 22 (30 - String.length "server {") *)


(* Expanding ... gives a Nest and another Cat *)
[(0, Flat, Cat (Nest (2, ...), Cat (..., ...)))]

(* Splitting Cat *)
[(0, Flat, Nest (2, ...)) ; (0, Flat, Cat (..., ...))]
```

Now we need to figure out how to handle `Nest`. Remember that the first element of our tuple denotes the current indentation level, so we can simply update that value with the additional indent size. The reason we cannot just reduce the remaining width by indent size is because a nested expression does not have an indent when printed flat. We hold the current indent size so that when a new line is started, we can begin with the appropriate whitespace count at the beginning:
```ocaml
(indent, mode, Nest (i, doc)) :: rest -> fits width ((indent + i, mode, doc) :: rest)

(* Applying to our list *)
[(2, Flat, ...) ; (0, Flat, Cat (..., ...))]

(* Expanding ... in the first triple *)
[(2, Flat, Cat(Line " ", Cat (..., ...))) ; (0, Flat, Cat (..., ...))]

(* Splitting the first Cat *)
[(2, Flat, Line " ") ; (2, Flat, Cat (..., ...)) ; (0, Flat, Cat (..., ...))]
```

Now we encounter a `Line`. Remember, this represents a separator that is optionally displayed as a line break. In its flat representation, the string it holds is how it should be displayed. In this case, the flat representation is a single space character. To check if it fits, we subtract the length of the flat representation and check whether the remaining triples fit on the line.

```ocaml
(indent, mode, Line sep) :: rest -> fits (width - String.length sep) rest

(* Applying to our list *)
[(2, Flat, Cat (..., ...)) ; (0, Flat, Cat (..., ...))] (* width: 22 -> (22 - 1) = 21 *)
```

At this point, we've defined each possible case for the `fits` function. Putting it together:
```ocaml
let rec fits width = function
  | _ when width < 0 -> false
  | [] -> true
  | (indent, mode, Text str) :: rest -> fits (width - String.length str) rest
  | (indent, mode, Cat (doc1, doc2)) :: rest -> fits width ((indent, mode, doc1) :: (indent, mode, doc2) :: rest)
  | (indent, mode, Line sep) :: rest -> fits (width - String.length sep) rest
  | (indent, mode, Nest (i, doc)) :: rest -> fits width ((indent + i, mode, doc) :: rest)
  | (indent, mode, Group doc) :: rest -> fits width ((indent, Flat, doc) :: rest)
```

Continually applying this function to our example gives us the following result:
```ocaml
...
[(2, Flat, Cat (..., ...)) ; (0, Flat, Cat (..., ...))] (* width: 21*)
[(2, Flat, Cat (Text {|host = "localhost",|}, Cat (..., ...))) ; (0, Flat, Cat (..., ...))]
[(2, Flat, Text {|host = "localhost",|}) ; (2, Flat, Cat (..., ...)) ; (0, Flat, Cat (..., ...))]
[(2, Flat, Cat (..., ...)) ; (0, Flat, Cat (..., ...))] (* width: 21 -> 2 *)
[(2, Flat, Cat (Line " ", Cat (Text "retry = ", ...))) ; (0, Flat, Cat (..., ...))]
[(2, Flat, Line " ") ; (2, Flat, Cat (Text "retry = ", ...)) ; (0, Flat, Cat (..., ...))]
[(2, Flat, Cat (Text "retry = ", ...)) ; (0, Flat, Cat (..., ...))] (* width: 2 -> 1 *)
[(2, Flat, Cat (Text "retry = ", ...)) ; (0, Flat, Cat (..., ...))]
[(2, Flat, Text "retry = ") ; (2, Flat, ...) ; (0, Flat, Cat (..., ...))]
[(2, Flat, ...) ; (0, Flat, Cat (..., ...))] (* width: 1 -> -7 *)
(* After this step, our width becomes negative and so the function returns false *)
-> false
```

While working through this example may have been a little complicated just to tell us that our text doesn't fit in one line (obviously!), what we have now is a general function that tells us whether a document can fit on the remaining space we have. You may have noticed that through this whole process, the `mode` of each triple has always been `Flat`. This is by design, because if we want to display a group flat, then every nested component must also be displayed flat. Since our initial call began with a flat triple, every subsequent triple will also be flat. Note that this wouldn't be true if we started with `Break`, because the case for a `Group` attempts to display each group flat.


Now we'll work on the actual `format` function. You'll notice that formatting largely takes the same form as our `fits` function, so most of the heavy-lifting has already been completed by our earlier implementation. Unlike `fits`, this function tracks the current column. Printing text increases the `col`, and a new line resets it to the indentation level. To build the final formatted string, we will use a mutable buffer that we can keep appending to (sorry to all the pure-functional heads 😬).

```ocaml
let format ~width doc =
  let buf = Buffer.create 256 in
  let rec go col = function
    | [] -> () (* do nothing to an empty list *)
    (* Cases that stay the same *)
    | (indent, mode, Cat (doc1, doc2)) :: rest ->
      go col ((indent, mode, doc1) :: (indent, mode, doc2) :: rest)
    | (indent, mode, Nest (i, doc)) :: rest -> go col ((indent + i, mode, doc) :: rest)
    (* Similar, but an additional expression to add to the buffer *)
    | (indent, mode, Text str) :: rest ->
      Buffer.add_string buf str;
      go (col + String.length str) rest
    (* For a Line, we check the mode to decide whether to display it in its flat representation or as a line break *)
    | (indent, mode, Line sep) :: rest ->
      (match mode with
       | Flat ->
         Buffer.add_string buf sep;
         go (col + String.length sep) rest
       | Break ->
         Buffer.add_string buf ("\n" ^ String.make indent ' ');
         go indent rest)
    (* Check whether there is space to render the group flat, if not, then enter Break mode*)
    | (indent, mode, Group doc) :: rest ->
      let new_mode =
        if mode = Flat || fits (width - col) [ indent, Flat, doc ] then Flat else Break
      in
      go col ((indent, new_mode, doc) :: rest)
  in
  go 0 [ 0, Break, doc ];
  Buffer.contents buf
;;
```

The two main differences in this function are how we handle `Line` and `Group`.

When we encounter a group, we first check what mode we are in. If `mode = Flat`, then we know that this group lies within content that *must* be rendered flat, so this current group must also be flat. Otherwise, we check if there is space in the remaining line to render this group flat using our `fits` function from before. If there is, then we know that we can render flat without issue, and so we recursively call the helper function `go` to render the group in `Flat` mode. If there is not enough room, we call `go` to render the group in `Break` mode.

When we encounter a `Line`, we check what mode we are in. If `mode = Flat`, then we use the flat representation of the separator (the string value associated with the constructor). If `mode = Break`, then we output a newline followed by spaces for indentation (`String.make indent ' '` creates a string of spaces `indent` characters long).

We call `go` starting in `Break` mode to allow the outermost group to check if it fits, adjusting to `Flat` if possible. Remember, it is possible for a subgroup within a `Break` to be rendered flat, but not the other way around. Thus if we started in `Flat`, then the entire group would be forced to be rendered flat.

Let's go back to the 40-column example:
```
server {
  host = "localhost",
  retry = policy(3, exponential)
}
```

1. `fits` first looks at the entire server group's flat representation and returns `false`. 
2. `go` renders the group in `Break` mode, so its `Line`s become newlines.
3. When reaching the nested `policy` group, `fits` examines the flat call and returns `true`.
4. `go` renders the `policy` flat, so its arguments stay together

We now have a basic pretty printer!

One question you may have is where the `doc` comes from. For our example, we constructed it by hand. However, a real source-code formatter would parse the input into a syntax, similar to the first steps of a compiler. It can then traverse that tree to build a document. The syntax and rules of each language define how breaks, groups, and indentation, laying out the structure of the document. Our pretty printer is only focused on how to display the content of the document based on the desired width.

