# Ruby: Understanding `define_method`

## What does this mean?

> `define_method` allows you to generate method names dynamically.

In simple terms, Ruby lets you create methods automatically instead of writing every method name manually.

**Dynamically** means that the method name can be supplied as a value while the program is running.

## 1. What is a method name?

A method is an action that an object can perform.

```ruby
def greet
  puts "Hello!"
end
```

In this example, `greet` is the method name.

## 2. Creating a method with `define_method`

```ruby
class Person
  define_method(:greet) do
    puts "Hello!"
  end
end

person = Person.new
person.greet
```

Output:

```text
Hello!
```

Here, `:greet` is a Symbol that Ruby uses as the method name. `define_method` creates the `greet` method inside the `Person` class.

## 3. Why is this useful?

Imagine you need five methods:

- `greet`
- `walk`
- `sleep`
- `eat`
- `dance`

You could write each method separately with `def`. Or you can use a loop and `define_method`:

```ruby
class Person
  [:greet, :walk, :sleep, :eat, :dance].each do |action|
    define_method(action) do
      puts "Performing #{action}"
    end
  end
end

person = Person.new

person.greet
person.walk
person.eat
```

Output:

```text
Performing greet
Performing walk
Performing eat
```

The loop goes through each Symbol in the array. On each iteration, `define_method(action)` creates a method with that name.

## 4. `def` vs. `define_method`

| `def` | `define_method` |
|---|---|
| You write the method name directly in the code. | You pass the method name as a value, such as a Symbol or String. |
| Useful for ordinary, explicitly named methods. | Useful when creating methods from data or inside loops. |

Example with `def`:

```ruby
class Person
  def greet
    puts "Hello!"
  end
end
```

Example with `define_method`:

```ruby
class Person
  define_method(:greet) do
    puts "Hello!"
  end
end
```

Both examples create a method called `greet`. The key difference is how the method is defined.

## 5. Remember this

- **`def`**: You explicitly write the method name.
- **`define_method`**: You provide the method name as a value, which allows Ruby to create methods programmatically.

**Simple analogy:** With `def`, you write each room's name and build it individually. With `define_method`, you give a building system a list of room names, and it creates a room for each name.

## 6. Check your understanding

Why might a developer use `define_method` instead of writing several separate methods with `def`?

A. Because `define_method` always makes methods execute faster.

B. Because `define_method` allows methods to be created dynamically, reducing repetitive code.

C. Because `def` cannot create instance methods.

**Correct answer: B.** `define_method` is useful when method names come from values or data and you want to create several methods programmatically.

---

*Ruby learning note — Dynamic method creation*
