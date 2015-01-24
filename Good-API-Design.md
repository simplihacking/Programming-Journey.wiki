###From Reddit
An abstract data type gives rise to a set of logical values, and an API is complete when you have constructor functions that let you make all the possible logical values, and have accessor functions that let you discriminate between any two logical values. If you can't construct all of the logical values, or there are logical values you can't discriminate, then the API is incomplete. An API exposes its representation when you can distinguish two implementations of the same logical value, either through construction or destruction.

A terrible API is incomplete and exposes its representation. A bad API is complete, but exposes its representation, or protects its representation at the cost of incompleteness. In one case you can accidentally develop dependencies on the rep, and in the other there will be things you want to do that you can't. A decent API is complete and does not expose its representation. There are very few of these.

A great API is complete, protects its representation, is very small, and does not make anything more expensive than it has to be. Great APIs may be mythical. :)

### Joshua Bloch
[Slides](http://www.infoq.com/articles/API-Design-Joshua-Bloch)  
[Video](http://www.youtube.com/watch?v=heh4OeB9A-c)  