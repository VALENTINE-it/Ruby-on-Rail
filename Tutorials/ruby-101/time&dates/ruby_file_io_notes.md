# Ruby File I/O --- Learning Notes

These notes collect everything covered so far about Ruby input/output
(I/O), reading and writing files, and handling file errors.

## 1. What is I/O?

**I/O** means **Input/Output**.

-   **Input**: information a program receives.
-   **Output**: information a program produces.

Ruby provides several tools for I/O:

-   `$stdin` --- standard input, usually the keyboard.
-   `$stdout` --- standard output, usually the terminal.
-   `$stderr` --- standard error output.
-   `File` --- works with files on disk.
-   `StringIO` --- lets you work with strings as if they were I/O
    streams.

## 2. Terminal input and output

### Displaying output with `puts`

``` ruby
puts "Hello, Ruby!"
```

`puts` displays text and adds a newline after it.

In IRB, you may see:

``` ruby
puts "Hello"
# Hello
# => nil
```

The `nil` is the return value of `puts`. It is not an error.

### Reading input with `gets`

``` ruby
puts "What is your name?"
name = gets
puts name
```

`gets` reads a line from standard input. It normally includes the
newline character at the end.

Use `chomp` to remove the trailing newline:

``` ruby
name = gets.chomp
```

Use `strip` when you want to remove whitespace from both the beginning
and end:

``` ruby
name = gets.strip
```

### String interpolation

Use `#{}` to insert a variable's value into a string:

``` ruby
name = "Valentine"
puts "Hello, #{name}!"
```

Output:

``` text
Hello, Valentine!
```

## 3. Converting input into other types

Input from `gets` is a string. Convert it when you need a number.

``` ruby
age = gets.chomp.to_i     # Integer
price = gets.chomp.to_f   # Float
```

You can also convert values to strings with `to_s`:

``` ruby
number = 21
message = number.to_s
```

For example, this causes a `TypeError` because it tries to add a string
and an integer:

``` ruby
"21" + 5
```

Convert the input first:

``` ruby
"21".to_i + 5
```

## 4. Reading files

Assume a file named `students.txt` contains:

``` text
Valentine
Brian
Grace
Kevin
```

### `File.read`

Reads the entire file and returns one string:

``` ruby
content = File.read("students.txt")
puts content
```

Use this when the file is reasonably small and you want all its contents
at once.

### `File.readlines`

Reads the file and returns an array containing its lines:

``` ruby
students = File.readlines("students.txt")
puts students.inspect
```

Each line is a string. By default, the line-ending newline is retained.

You can access an individual line using its index:

``` ruby
puts students[1] # Brian
```

Ruby arrays use zero-based indexing:

-   `students[0]` --- first line
-   `students[1]` --- second line
-   `students[2]` --- third line

You can display each line with its index:

``` ruby
students.each_with_index do |student, index|
  puts "#{index}: #{student}"
end
```

### `File.foreach`

Processes a file one line at a time:

``` ruby
File.foreach("students.txt") do |student|
  puts student
end
```

This is useful for large files because it does not need to load the
entire file into memory at once.

### Quick comparison

  -----------------------------------------------------------------------
  Method                  What it returns or does Typical use
  ----------------------- ----------------------- -----------------------
  `File.read`             One string containing   Read a small file all
                          the whole file          at once

  `File.readlines`        An array of lines       Access lines by index
                                                  or process an array

  `File.foreach`          Yields each line to a   Process a file line by
                          block                   line
  -----------------------------------------------------------------------

## 5. Writing files

### `File.write`

Writes content to a file:

``` ruby
File.write("students.txt", "Valentine")
```

By default, this replaces the existing contents of the file. If the file
does not exist, Ruby creates it when possible.

### `File.open` with write mode

``` ruby
File.open("students.txt", "w") do |file|
  file.write("Valentine")
end
```

The `"w"` mode opens the file for writing and truncates its existing
contents.

When `File.open` is used with a block, Ruby automatically closes the
file when the block finishes, including when an exception interrupts the
block.

### Writing a newline with `puts`

`write` does not automatically add a newline:

``` ruby
file.write("Valentine")
```

`puts` adds a newline:

``` ruby
file.puts("Valentine")
```

### Appending to a file

Use append mode (`"a"`) to add content to the end without replacing
existing content:

``` ruby
File.open("students.txt", "a") do |file|
  file.puts("Grace")
end
```

## 6. Common file modes

  -----------------------------------------------------------------------
  Mode                                Meaning
  ----------------------------------- -----------------------------------
  `"r"`                               Read an existing file

  `"w"`                               Write; create the file if needed
                                      and truncate existing contents

  `"a"`                               Append; create the file if needed
                                      and write at the end

  `"r+"`                              Read and write an existing file
                                      without initially truncating it

  `"w+"`                              Read and write; truncate the file
                                      first

  `"a+"`                              Read and append; writes go to the
                                      end
  -----------------------------------------------------------------------

Be careful with `"w"` and `"w+"`: opening a file in these modes removes
its existing contents.

## 7. A simple student registration program

This program asks for a student's name and appends it to `students.txt`:

``` ruby
puts "Enter student name:"
name = gets.chomp

File.open("students.txt", "a") do |file|
  file.puts(name)
end

puts "Student registered successfully!"
```

Why use `"a"`? Because registration should add a new record without
deleting the existing student records.

## 8. Handling file errors

File operations can fail. For example:

-   The file or directory does not exist.
-   The program does not have permission to access the file.
-   The path is incorrect.
-   The file cannot be accessed for another reason.

Ruby reports many such problems as exceptions.

### `begin`, `rescue`, and `end`

Use `begin` and `rescue` to handle an exception:

``` ruby
begin
  content = File.read("missing.txt")
  puts content

rescue
  puts "Something went wrong while reading the file."
end
```

-   `begin` starts the code that might raise an exception.
-   `rescue` handles an exception.
-   `end` closes the error-handling structure.

A bare `rescue` catches `StandardError` and its subclasses. It is often
better to rescue a specific exception so you do not accidentally hide
unrelated programming errors.

### Handling specific file exceptions

``` ruby
begin
  content = File.read("students.txt")
  puts content

rescue Errno::ENOENT
  puts "Error: The file does not exist!"

rescue Errno::EACCES
  puts "Error: You don't have permission to access this file!"
end
```

Two useful exceptions:

  Exception         Meaning
  ----------------- ------------------------------------------------
  `Errno::ENOENT`   The requested file or directory does not exist
  `Errno::EACCES`   Permission denied

### Using `ensure`

Use `ensure` for code that must run whether an exception occurs or not:

``` ruby
begin
  puts File.read("students.txt")

rescue Errno::ENOENT
  puts "File not found!"

ensure
  puts "File operation completed."
end
```

`ensure` runs after the `begin`/`rescue` section whether the operation
succeeds or raises an exception.

## 9. Practical safe-reading program

Save this as `safe_read.rb`:

``` ruby
begin
  content = File.read("students.txt")
  puts "Student Records:"
  puts content

rescue Errno::ENOENT
  puts "Error: students.txt was not found!"

ensure
  puts "Program finished."
end
```

Run it from the terminal:

``` bash
ruby safe_read.rb
```

To see the error-handling branch, temporarily rename `students.txt` and
run the program again. It should print the not-found message and then
the message from `ensure`.

## 10. A complete example: reading and adding students

``` ruby
puts "Current students:"

begin
  File.foreach("students.txt") do |student|
    puts student
  end

rescue Errno::ENOENT
  puts "No student file found yet."
end

puts "Enter a new student name:"
name = gets.chomp

begin
  File.open("students.txt", "a") do |file|
    file.puts(name)
  end

  puts "Student registered successfully!"

rescue Errno::EACCES
  puts "You do not have permission to update the student file."
end
```

This example combines line-by-line reading, terminal input, append mode,
and specific error handling.

## 11. Key points to remember

1.  I/O means Input/Output.
2.  `gets` reads terminal input; `gets.chomp` removes the trailing
    newline.
3.  Terminal input is a string until you convert it, for example with
    `to_i` or `to_f`.
4.  `File.read` reads the entire file into one string.
5.  `File.readlines` returns an array of lines.
6.  `File.foreach` processes a file one line at a time.
7.  `File.write` replaces existing file contents by default.
8.  `"w"` writes and truncates; `"a"` appends.
9.  `puts` adds a newline; `write` does not automatically add one.
10. `File.open` with a block automatically closes the file.
11. Use `rescue` to handle exceptions and prefer specific exception
    classes where practical.
12. Use `ensure` for code that must run whether an exception occurs or
    not.

## 12. Suggested practice

Try these exercises in your own Ruby project:

1.  Create a `students.txt` file containing four student names.
2.  Read and print the entire file using `File.read`.
3.  Read the file using `File.readlines` and print the second student.
4.  Use `each_with_index` to print every student with their index.
5.  Use `File.foreach` to print the file one line at a time.
6.  Ask the user for a new student name and append it using `"a"` mode.
7.  Change the filename in a `File.read` call to a file that does not
    exist and handle `Errno::ENOENT`.
8.  Add an `ensure` block that prints a completion message.

------------------------------------------------------------------------

*End of notes --- Ruby File I/O topics covered so far.*
