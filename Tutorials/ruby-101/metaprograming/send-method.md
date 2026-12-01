# Understanding Ruby's `send` Method

## 1. What is `send`?

Ruby's `send` method lets you call another method on an object dynamically. You provide the method name as a symbol or string.

Normally, you call methods directly:

```ruby
robot.walk
robot.talk
robot.compute
```

With `send`, you can choose the method at runtime:

```ruby
robot.send(:walk)
robot.send(:talk)
robot.send(:compute)
```

**Key idea:** `send` is useful when the method you need to call is determined while the program is running.

## 2. A simple example

Imagine a robot that can perform three actions:

```ruby
class Robot
  def walk
    puts "Robot is walking"
  end

  def talk
    puts "Robot is talking"
  end

  def compute
    puts "Robot is computing"
  end
end

robo_joe = Robot.new

actions = [:walk, :talk, :compute]

actions.each do |action|
  robo_joe.send(action)
end
```

Output:

```text
Robot is walking
Robot is talking
Robot is computing
```

What happens?

- `robo_joe` is an instance of the `Robot` class.
- `actions` is an array containing method names as symbols.
- `each` visits every symbol in the array.
- `send(action)` calls the method whose name is stored in `action`.

For example, when `action` is `:walk`, Ruby executes:

```ruby
robo_joe.send(:walk)
```

That is equivalent to:

```ruby
robo_joe.walk
```

## 3. Passing arguments to `send`

`send` can also pass arguments to the method it invokes.

```ruby
class User
  def greet(name)
    puts "Hello, #{name}!"
  end
end

user = User.new

user.send(:greet, "Valentine")
```

Output:

```text
Hello, Valentine!
```

Here:

- `:greet` is the method Ruby should call.
- `"Valentine"` is the argument passed to `greet`.

This is equivalent to:

```ruby
user.greet("Valentine")
```

## 4. Building a flexible query method

Suppose you have a collection of users and want to find users by different attributes, such as their name or age.

```ruby
class User
  attr_accessor :name, :age

  def initialize(name, age)
    @name = name
    @age = age
  end
end

users = [
  User.new("John", 25),
  User.new("Mary", 30),
  User.new("Peter", 22)
]

def find_by_attribute(users, attribute, value)
  users.select do |user|
    user.send(attribute) == value
  end
end

result = find_by_attribute(users, :age, 30)

puts result.first.name
```

Output:

```text
Mary
```

### How does it work?

The method `find_by_attribute` receives three arguments:

1. `users` — the array of user objects to search.
2. `attribute` — the method name to call on each user.
3. `value` — the value to compare against.

This line is the important part:

```ruby
user.send(attribute) == value
```

If `attribute` is `:age`, Ruby calls:

```ruby
user.send(:age)
```

This is equivalent to:

```ruby
user.age
```

If `attribute` is `:name`, Ruby calls:

```ruby
user.send(:name)
```

This is equivalent to:

```ruby
user.name
```

The `select` method returns the users whose selected attribute matches the requested value.

The benefit is flexibility: one method can search by different attributes instead of requiring a separate search method for each attribute.

## 5. `send` vs `public_send`

Ruby also provides `public_send`.

| Method | What it can call |
|---|---|
| `send` | Public, protected, and private methods |
| `public_send` | Public methods only |

Example:

```ruby
class Account
  def public_info
    puts "This is public information"
  end

  private

  def secret
    puts "This is private information"
  end
end

account = Account.new

account.send(:secret)        # Calls the private method
account.public_send(:secret) # Raises NoMethodError
```

**Security note:** Be careful when passing untrusted, user-provided input to `send`. A user might cause your program to invoke methods you did not intend to expose. Prefer `public_send` when you only need to call public methods, and validate method names against an explicit allowlist.

## 6. Key takeaways

- `send` dynamically invokes a method on an object.
- The method name can be supplied as a symbol or string.
- You can pass arguments to the method through `send`.
- It is useful when the method to call is chosen at runtime.
- `public_send` restricts calls to public methods.
- Use dynamic method calls carefully, especially with external input.

Remember:

```ruby
object.send(:method_name)
```

is generally equivalent to:

```ruby
object.method_name
```

The difference is that `send` lets the method name be selected dynamically.

## 7. Check your understanding

What will this code print?

```ruby
class Calculator
  def add
    puts 10 + 5
  end

  def subtract
    puts 10 - 5
  end
end

calc = Calculator.new
operation = :add

calc.send(operation)
```

Choose one answer:

- **A.** `5`
- **B.** `15`
- **C.** `:add`
- **D.** An error

**Correct answer: B — `15`.**

Why? The variable `operation` contains the symbol `:add`. Therefore, `calc.send(operation)` calls the `add` method, which prints `10 + 5`, or `15`.
