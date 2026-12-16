# #Internship-Notes

# Software Development:
It is the process of designing, building, testing, and maintaining programs that solve a probem.
## Steps involved in Software development:
1. Requirement gathering take inputs and understand what needs to be built & why
2. Design: plan the architecture, database, and screens before coding
3. Development: write the code (in today's world AI is used to write the codes)
4. Testing: run and test the product, find and fix bugs
5. Deployment: release it to users
6. Maintenance: fix issues, add features, improve performance

## Full Stack:
A full stack is a set of technologies layered together to build one complete application. A full stack developer can work on every layer: what the user sees, the logic behind it, and the data underneath.

**1. Front end (user interface)**:
Everything that runs in the user's browser or app, side with which the user interacts.
• HTML: the structure (headings, forms, buttons)
• CSS: the styling (colors, layout, responsiveness)
• JavaScript: the behavior (clicks, validation, updating the page without reloading)
• Frameworks: React, Angular, or Vue make large interfaces easier to build

**2. Back end (server side)**:
The code that runs on a server, hidden from the user.
• Receives requests from the front end
• Applies business rules (applies the conditions given as input)
• Talks to the database and sends back a response.

**3. Database**:
Where data is stored permanently.
• Relational (SQL): A relational database stores data in tables (like spreadsheets)
and lets those tables be linked to each other through shared values. The "relation"
is the link between the tables.
• Non-relational (NoSQL): A non-relational database stores data without the fixed
table-and-column structure of a relational database. Instead of forcing everything
into rows and columns linked by foreign keys, it uses more flexible formats suited to
the kind of data you have.

**4. Supporting layers**:
• APIs: how front end and back end communicate, usually REST with JSON
• Version control: Git - Version control is a system that tracks every change made to your code over time, so you can see what changed, who changed it, when.
• Deployment and servers
• Security: login, authentication, protecting data.

# Rust Language:
Rust is a statically typed, compiled systems programming language designed for high performance, memory safety, and safe concurrency without a garbage collector.

## **The Main Strengths:**
**• Safe memory with no pauses:** In many languages, a background cleaner (garbage collector) pauses your app to clean up unused memory. In Rust, the compiler checks who "owns" each 
piece of data and cleans it up the moment it is no longer needed—no pauses, and no accidental crashes from using freed memory.

**• Safer multi-core code:** Running tasks in parallel can cause messy clashes when two parts of a program edit the same data at once. Rust catches those clashes
while compiling, so fixing bugs happens early instead of in production.

**• One built-in toolkit:** cargo handles building your project, adding libraries, running tests, and formatting code using one set of commands instead of stitching together separate tools.

**Garbage collection (GC)** is an automatic memory management mechanism where a
language finds and frees heap memory that a program can no longer reach. Instead of requiring developers to manually free every allocation, 
the collector reclaims dead objects, so memory stays available for new allocations.

Heap memory is the part of a program's memory used for dynamic allocation: data whose size or lifetime isn't known until the program is running.

## Step-by-Step Learning Roadmap:

**1.Write and run your first main function:**
Every runnable single-file program in an online compiler starts at fn main()

```rust
fn main() {
 println!("Hello from Rust!");
}
```

the ! in println!—it is a macro rather than a regular function.

**2. variables, mutability, and shadowing:**
### Immutability by Default (let)
When you write let x = 5;, x is bound to 5 and cannot be changed in place. If you try x
= 6;, rustc rejects it at compile time
### Mutable Bindings (mut)
Add mut after let when the same bindings needs to be updated
### Shadowing (Re-declaring with let)
Shadowing happens when you declare a new variable with the same name using let. The
new binding hides ("shadows") the earlier one for the rest of its scope, without needing mut
on the original variable.

**3. Primitive Types & Compound Types:**

| Category | Description | Status |
| --- | --- | --- |
| Signed integers | i8, i16, i32 (default), i64, i128, isize | let temp: i32 = -12; |
| Unsigned integers | u8, u16, u32, u64, u128, usize (index size) | let age: u8 = 25;| 
| Floating-point | f32, f64 (default) | let pi: f64 = 3.14; |
| Boolean | bool (true or false) | let ok: bool = true; |
| Character | char (4-byte Unicode scalar, single quotes) | let grade: char = 'A'; |

• **Tuple (T1, T2, ...):** Fixed length; can mix different types. Access elements with .0, .1, or destructure into variables.
• **Array [T; N]:** Fixed length N; all elements must share the same type T. Access elements with [index].

**4. Functions, Statements & Expressions**
Functions are declared with fn :
• Statements perform an action and end with ; (they do not evaluate to a value).
• Expressions evaluate a value and omit the trailing ;. The final expression in a function body is automatically returned.

**5. Control Flow (if, loop, while, for):**
## if / else
Conditions do not need parentheses and must evaluate strictly to bool
```
fn main() {
 let score = 78;
 let grade = if score >= 90 {
 'A'
 } else if score >= 75 {
 'B'
 } else {
 'C'
 }; // semicolon closes the `let` statement
 println!("Grade: {grade}")
}
```
## Loops
1. loop: Repeats forever until break. Can return a value after
break.
2. while: Repeats while a condition is true.
3. for: Iterates safely over ranges (1..5 excludes 5; 1..=5 includes 5)

```
fn main() {
 // 1. `loop` returning a value
 let mut tries = 0;
 let found = loop {
 tries += 1;
 if tries == 3 {
 break tries * 10; // returns 30
 }
 };
 // 2. `while`
 let mut n = 3;
 while n > 0 {
 print!("{n} ");
 n -= 1;
 }
 println!("| found = {found}");
 // 3. `for` over a range and an array
 for i in 1..=3 {
 println!("step {i}");
 }
}
```
6. Ownership & Borrowing:
Simply stack values (i32, bool, char, tuples of stack types) implement copy-assigning them duplicates the value.

### Ownership rules:
1. Each value has one owner.

2. When the owner goes out of scope }, Rust automatically frees the
memory.

3. Assigning or passing a non-Copy value moves ownership unless you
borrow it with &.
• &T (immutable reference): Read-only borrow. You can have many
active &T borrows at once.
• &mut T (mutable reference): Read-write borrow. You can have only
one &mut T at a time (and no &T simultaneously), preventing data
races.
```
fn main() {
 let mut city = String::from("Chennai");
 // Immutable borrow: `print_len` reads `city` without taking
ownership
 print_len(&city);
 // Mutable borrow: `add_country` modifies `city` in place
 add_country(&mut city);
 println!("Updated: {city}"); // `city` is still valid here!
}
fn print_len(s: &String) {
 println!("Length of '{}' is {}", s, s.len());
}
fn add_country(s: &mut String) {
 s.push_str(", India");
}
```
