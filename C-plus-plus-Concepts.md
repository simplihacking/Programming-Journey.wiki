Had a Doubt from C++ Style Guide by Bjarne Stroustrup.
### What exactly is the author trying to achieve by the second template example in reference to first.

    template<int M, int K, int S> struct Unit { // a unit in the MKS system
    enum { m=M, kg=K, s=S };
    };
    template<typename Unit> // a magnitude with a unit
    struct Value {
               double val; // the magnitude
               explicit Value(double d) : val(d) {} // construct a Value from a double
    };
    using Speed = Value<Unit<1,0,-1>>; // meters/second type
    using Acceleration = Value<Unit<1,0,-2>>; // meters/second/second type>

### Explanation:
Author is trying to create datatypes that would resemble physical
quantities. For example he is creating speed above

using Speed = Value<Unit<1,0,-1>>;

Unit<1,0,-1>  => This creates a structure called unit which denotes a
quantity which has distance divided by time. I think negative is for
denominator  (m/s)
It doesn't really store anything, just a type.

Now this type is used to create a new Value type that represents m/s
and its called Speed using the using declarative.

So now you could say Speed s (1.25)  to create an object s which is of
type speed with value 1.25

Similarly for Acceleration.

## C
[C Build Process](http://nethack4.org/blog/building-c.html)  

##Other References
[C++ Idioms](http://en.wikibooks.org/wiki/More_C++_Idioms)  

