View the [source code](/Steve53/examples-ruby/blob/master/03-functions/functions.rb).

File

    ruby functions.rb

Interpreter

    $irb
    irb(main):001:0> def greeting
    irb(main):002:1> puts "Hello"
    irb(main):003:1> end
    => nil
    irb(main):004:0> greeting
    Hello
    => nil

Demonstrates declaring and initializing variables of several types. Demonstrates performing operations on variables and printing the values
of variables.Demonstrates how to define functions and call them.

Some people say Ruby has no functions, only methods. Others
use *function* to mean the kind of methods we define in
this program.

    def greeting
      puts "Hello Steve"
    end

We say these methods are defined at *top-level*. 
Methods defined at top-level become private instance methods
of the Object class. Here, top-level is behaving like a class, not
an instance of a class.

    method(:greeting).owner #=> Object
    Object.private_method_defined(:greeting) #=> true

For a discussion of how top-level sometimes behaves like an object
and sometimes behaves like a class, see
[What is the Ruby Top-Level?](https://banisterfiend.wordpress.com/2010/11/23/what-is-the-ruby-top-level/).
