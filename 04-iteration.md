
View the [source code](/Steve53/examples-ruby/blob/master/04-iteration/iteration.rb).

File

    ruby iteration.rb

Interpreter

    irb(main):002:0> [2, 3, 5, 7, 11, 13].each {|p| puts p*p}
    4
    9
    25
    49
    121
    169
    => [2, 3, 5, 7, 11, 13]


Demonstrates iterator methods and loops.

In Ruby, we can associate a block of code with a method invocation.

The number 1 is object, an instance of the
[**Fixnum**](http://ruby-doc.org/core-2.2.0/Fixnum.html) class.

**Fixnum** inherits from the
[**Integer**](http://ruby-doc.org/core-2.2.0/Integer.html) class.
And the **Ingeger** class defines an
[**upto**](http://ruby-doc.org/core-2.2.0/Integer.html#upto-method) method.
The **upto** method is an iterator. We associate an invocation of the
**upto** method with a block of code: <code>{|j| print j}</code>.

    irb(main):033:0* 1.class
    => Fixnum
    irb(main):034:0> Fixnum.superclass
    => Integer
    irb(main):035:0> 1.upto(4) {|j| print j}
    1234=> 1

The array [5, 2, 4] is an object, an instance of the
[**Array**](http://ruby-doc.org/core-2.2.3/Array.html) class.
And the **Array** class defines an
[**each**](http://ruby-doc.org/core-2.2.3/Array.html#each-method) method.
The **each** method is an iterator. We associate an invocation of the
**each** method with a block of code.

    irb(main):036:0> [5, 2, 4].class
    => Array
    irb(main):038:0> [5, 2, 4].each {|j| print j}
    524=> [5, 2, 4]

The [**Hash**](http://ruby-doc.org/core-2.2.3/Hash.html) class
also defines an [**each**](http://ruby-doc.org/core-2.2.3/Hash.html#each-method) method.

    irb(main):039:0> {:steve=>63, :nick=>23}.class
    => Hash
    irb(main):040:0> {:steve=>63, :nick=>23}.each {|k,v| print "#{k} is #{v}.  "}
    steve is 63.  nick is 23.  => {:steve=>63, :nick=>23}

The [**Range**](http://ruby-doc.org/core-2.2.3/Range.html) class
also defines an [**each**](http://ruby-doc.org/core-2.2.3/Range.html#each-method) method.

    irb(main):041:0> (3..7).each {|j| print j}
    34567=> 3..7

We can use arrays, hashes, and ranges in **for** loops.

    irb(main):042:0> for j in [5, 4, 1] do
    irb(main):043:1* print j
    irb(main):044:1> end
    541=> [5, 4, 1]

    irb(main):045:0> for p in  {:steve=>63, :nick=>23} do
    irb(main):046:1* puts p
    irb(main):047:1> end
    steve
    63
    nick
    23
    => {:steve=>63, :nick=>23}

    irb(main):048:0> for j in (1...5) do
    irb(main):049:1* print j
    irb(main):050:1> end
    1234=> 1...5

And we also have a **while** loop.

    irb(main):060:0> b = 500
    => 500
    irb(main):061:0> while b < 700
    irb(main):062:1> b *= 1.09
    irb(main):063:1> print b, " "
    irb(main):064:1> end
    545.0 594.0500000000001 647.5145000000001 705.7908050000002 => nil










