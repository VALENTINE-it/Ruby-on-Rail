# Understanding `method_missing` in Ruby

## 1. What is `method_missing`?

In Ruby, when you call a method that an object does not define, Ruby normally raises a `NoMethodError`.

```ruby
class User
end

user = User.new
user.greet
```

Ruby reports an error similar to:

```text
NoMethodError: undefined method `greet' for #<User>
```

Ruby gives objects a special method called `method_missing`. If it is defined, Ruby calls it when a method lookup fails.

Think of `method_missing` as a fallback handler for undefined method calls:

> “If someone calls a method I don't have, let me decide how to handle it.”

## 2. Basic syntax

```ruby
def method_missing(method_name, *args, &block)
  puts "You called a method that doesn't exist: #{method_name}"
end
```

The parameters are:

| Parameter | Meaning |
|---|---|
| `method_name` | The name of the missing method, usually a symbol |
| `*args` | Any positional arguments passed to that method, collected into an array |
| `&block` | The block passed to the method, if one was supplied |

For example:

```ruby
class User
  def method_missing(method_name, *args, &block)
    puts "Method called: #{method_name}"
    puts "Arguments: #{args.inspect}"
    puts "Block supplied: #{!block.nil?}"
  end
end

user = User.new

user.greet("Valentine")
user.walk(10, "minutes") { puts "Walking" }
```

Possible output:

```text
Method called: greet
Arguments: ["Valentine"]
Block supplied: false
Method called: walk
Arguments: [10, "minutes"]
Block supplied: true
```

Ruby calls `method_missing` instead of immediately raising `NoMethodError`.

## 3. A practical example: dynamic behaviour

Imagine a greeting system that responds to a small set of supported greeting names.

```ruby
class Greeting
  def method_missing(method_name, *args)
    greetings = {
      hello: "Hello!",
      welcome: "Welcome!",
      goodbye: "Goodbye!"
    }

    if greetings.key?(method_name)
      puts greetings[method_name]
    else
      super
    end
  end
end

greeting = Greeting.new

greeting.hello
greeting.welcome
greeting.goodbye
greeting.hi
```

Output:

```text
Hello!
Welcome!
Goodbye!
NoMethodError
```

The `hi` call is not in the supported list, so the code calls `super`.

Inside `method_missing`, `super` passes the call to the inherited implementation. Ruby's default implementation raises `NoMethodError`.

**Good practice:** Use `super` for unsupported method calls rather than raising a generic error yourself. This preserves Ruby's normal missing-method behaviour.

## 4. Understanding delegation with a Presenter

Delegation means allowing one object to pass a method call to another object.

Imagine a `User` object:

```ruby
class User
  attr_accessor :first_name, :last_name, :age

  def initialize(first_name, last_name, age)
    @first_name = first_name
    @last_name = last_name
    @age = age
  end
end
```

Now create a `Presenter` that forwards methods it does not define to the wrapped object:

```ruby
class Presenter
  def initialize(object)
    @object = object
  end

  def method_missing(method_name, *args, &block)
    puts "Delegating #{method_name}"
    @object.public_send(method_name, *args, &block)
  end

  def respond_to_missing?(method_name, include_private = false)
    @object.respond_to?(method_name, include_private) || super
  end
end
```

Use it:

```ruby
user = User.new("Valentine", "Omondi", 21)
presenter = Presenter.new(user)

puts presenter.first_name
puts presenter.age
```

Output:

```text
Delegating first_name
Valentine
Delegating age
21
```

What happened?

1. A `User` object was created.
2. The object was passed into `Presenter`.
3. We called `first_name` on the presenter.
4. The presenter did not define `first_name`, so Ruby called `method_missing`.
5. The presenter forwarded the call to the wrapped `User` object.
6. The `User` object returned the value.

The presenter can also define its own methods. Those methods take priority over delegation:

```ruby
class UserPresenter < Presenter
  def last_name
    "#{@object.last_name[0]}."
  end

  def full_name
    "#{first_name} #{last_name}"
  end
end

user = User.new("Valentine", "Omondi", 21)
presenter = UserPresenter.new(user)

puts presenter.full_name
puts presenter.age
```

Output:

```text
Valentine O.
Delegating first_name
Delegating age
21
```

Here, `last_name` is handled by `UserPresenter`, while `first_name` and `age` are delegated to the wrapped object.

> Note: `public_send` only calls public methods. This is generally safer than `send` when forwarding calls from outside an object. For production delegation, Ruby's `SimpleDelegator` from the standard `delegate` library is often a better option.

## 5. Dynamic aliases with `method_missing`

Another possible use is supporting alternative names for methods.

For example, suppose we want `saludar` to act as an alias for `greet`.

```ruby
class Mimic
  def self.mimic(alias_name, original_name)
    @mimic_lookup ||= {}
    @mimic_lookup[alias_name.to_sym] = original_name.to_sym
  end

  def self.mimic_lookup
    @mimic_lookup || {}
  end

  def method_missing(method_name, *args, &block)
    original_name = self.class.mimic_lookup[method_name.to_sym]

    if original_name
      public_send(original_name, *args, &block)
    else
      super
    end
  end

  def respond_to_missing?(method_name, include_private = false)
    self.class.mimic_lookup.key?(method_name.to_sym) || super
  end
end

class Alpaca < Mimic
  mimic :saludar, :greet

  def greet
    puts "Hey there"
  end
end

buddy = Alpaca.new

puts buddy.respond_to?(:saludar)
buddy.saludar
buddy.welcome
```

Output:

```text
true
Hey there
NoMethodError
```

The `saludar` call is not a normally defined instance method. `method_missing` looks up its alias and forwards the call to `greet`.

The `welcome` call has no matching alias, so Ruby raises `NoMethodError`.

This example uses a class-instance variable for the lookup table, rather than a class variable (`@@variable`), to keep the mapping associated with the class that defines it.

For a simple, permanent alias, Ruby already provides `alias_method`. Use `method_missing` when you specifically need dynamic lookup or forwarding.

## 6. Why override `respond_to_missing?`?

Consider this class:

```ruby
class User
  def method_missing(method_name, *args)
    if method_name == :greet
      puts "Hello Valentine"
    else
      super
    end
  end
end

user = User.new

user.greet
puts user.respond_to?(:greet)
```

The greeting works, but `respond_to?(:greet)` returns `false`.

Why? Ruby does not automatically know that `method_missing` handles `greet`.

Override `respond_to_missing?` to tell Ruby which dynamic methods are supported:

```ruby
class User
  def method_missing(method_name, *args)
    if method_name == :greet
      puts "Hello Valentine"
    else
      super
    end
  end

  def respond_to_missing?(method_name, include_private = false)
    method_name == :greet || super
  end
end

user = User.new

puts user.respond_to?(:greet)
```

Output:

```text
true
```

**Remember:** When you implement dynamic methods using `method_missing`, also implement `respond_to_missing?`. This keeps introspection methods such as `respond_to?` accurate.

## 7. `method_missing` vs `begin/rescue`

These features solve different problems.

| `method_missing` | `begin/rescue` |
|---|---|
| Handles calls to undefined methods | Handles exceptions raised while code runs |
| Runs when method lookup fails | Runs when an exception is raised inside the protected block |
| Useful for dynamic behaviour and delegation | Useful for error handling and recovery |

Example using `method_missing`:

```ruby
class Test
  def method_missing(name, *args)
    puts "#{name} does not exist, but I caught the call!"
  end
end

Test.new.hello
```

Example using `begin/rescue`:

```ruby
begin
  10 / 0
rescue ZeroDivisionError
  puts "Cannot divide by zero"
end
```

## 8. Key points to remember

- `method_missing` is a special Ruby method called when a method cannot be found through normal method lookup.
- The first parameter is the missing method's name.
- `*args` collects the positional arguments.
- `&block` captures a supplied block.
- Use `super` when you cannot handle the missing method.
- Use `respond_to_missing?` to make `respond_to?` recognise dynamically handled methods.
- Common uses include delegation, dynamic APIs, and DSLs.
- Avoid using `method_missing` when ordinary methods, `alias_method`, or explicit delegation would be clearer.

## 9. Practice questions

Try answering these without looking back at the notes:

1. What happens when Ruby calls a method that an object does not define?
2. What does `*args` represent inside `method_missing`?
3. What is the purpose of `&block`?
4. What does `super` do inside `method_missing`?
5. Why should you override `respond_to_missing?`?
6. In the Presenter example, which object actually provides the `age` method?
7. What is the difference between `method_missing` and `begin/rescue`?

### Small coding challenge

Create a class called `Calculator` with a `method_missing` method.

It should:

- Handle calls to `add` by adding the supplied numbers.
- Handle calls to `subtract` by subtracting the second number from the first.
- Call `super` for any other method.
- Implement `respond_to_missing?` so that `respond_to?(:add)` and `respond_to?(:subtract)` both return `true`.

Test it with:

```ruby
calculator = Calculator.new

puts calculator.add(10, 5)       # 15
puts calculator.subtract(10, 5)  # 5
puts calculator.respond_to?(:add) # true
puts calculator.multiply(2, 3)    # NoMethodError
```
