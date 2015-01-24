### Closures
closures are a poor man's objects. languages with no objects can use them to store/reify some live/in-scope data into it and then pass it to the calling context for it to use it at some later time.

application: i can simulate objects. combined with functions as first-class values, I can partially evaluate a function application and lazily do the rest of the computation later when the rest of the arguments are available. im sure there are more applications.

scalable code can mean different things depending on context. but the most important context is that your program must not only run for small arguments but also for huge arguments (data), it should scale when the size of data increases, in other words, its time and space complexity must be linear (O(n)) or better than linear. If its not a program but a framework, it should not crash or become slow when it has a lot of users or when a user is using it in a "heavy" manner.


### Difference between Shell and Terminal
[Link](http://www.quora.com/Unix/Why-use-xterm-if-you-already-have-a-shell/answer/Paul-Reiber)  

### Memory Management
[malloc](http://danluu.com/malloc-tutorial/)