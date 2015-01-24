### LISP Design
They are ugly so that your code can be beautiful.
This is a frequently misunderstood point.  A lot of programmers who
get transfixed by some blinding elegance never understand that what
they have to work with is elegant because a lot of the dirty details
have been wiped under the carpet.  They sort of get this requirement
that from this point onward, /all/ code must be "elegant".  I have
come to believe that elegance, to be achieved where it did not
previously exist, you must do a lot of hard, dirty work.  The simpler
and more elegant you want the abstraction to be, the more time and
effort you must expend on its fundamentals and its implementation.

-Erik Naggum http://groups.google.com/group/comp.lang.lisp/browse_thread/thread/d64f5b364d5ffce8/b5c72fc530404d39

More and more, people see that solving any problem is a question of
acquiring knowledge and having respect for the cognitive and
epistemological processes involved in the human brain: use what you
know, learn what you can, and if you have to guess, be aware that you
do so you can go back and update your guesses when you (hopefully)
learn more.
-Erik Naggum http://groups.google.com/group/comp.lang.lisp/msg/917737b7cc8510e3?dmode=source&output=gplain
- more from Erik:

The only way to improve your work or life is by understanding and
examining why you do what you do.

People search for the meaning of life, but this is the easy question:
we are born into a world that presents us with many millenia of
collected knowledge and information, and all our predecessors ask of
us is that we not waste our brief life ignoring the past only to
rediscover or reinvent its lessons badly.

Elegance is necessarily unnatural, only achieveable at great
expense. If you just do something, it won't be elegant, but if you do
it and then see what might be more elegant, and do it again, you
might, after an unknown number of iterations, get something that is
very elegant.

Sometimes, the only way to learn something really well is to revert to
the state of mind of a novice and reawaken to the raw observations
that you have accumulated instead of relying on the conclusions you
have reached from the exogenous premises absorbed through teaching and
bookish learning.
-Erik Naggum http://groups.google.com/group/comp.lang.lisp/msg/f7bc99564506e851

Nothing beats exposure to several different ways to explain the same
concept to get rid of artefacts of one style.  The same applies to
computer concepts, where there are so many vastly different approaches
to the same core ideas.  The ability to recognize the same thing in
different clothing and shapes is like being able to read both
handwriting and print mirrored and rotated or the ability to
manipulate 3D objects in your head.  It takes serious amounts of
practice, but, like juggling, teaches you something you could not
explain without knowing it.  Computer programming is like the ablility
or skill to see what Picasso saw from all the different angles at
once.  If it is an art, the crucial element of art is to look at
things from an angle that produces new insight or at least has that
potential.  The fall-out of reading lots of textbooks at various
levels is that you can actually recomment something to people.  "This
is the best book I have read on <whatever>" has no merit if you have
only read one.  The incredible chore of an academic education or even
a liberal education acquired on your own from reading something like
the Harvard Classics or Britannica's Great Books is that the whole
point is to acquire the ideas of many people and this is painfully
time-consuming.
But if you only want one other person's ideas or are
inclined to believe only one set of ideas at a time, I hope it is not
confused with education.
-Erik Naggum http://groups.google.com/group/comp.lang.lisp/msg/f7bc99564506e851

A system needs to be alive and workable even when other people than the first
  enthusiasts start using it.  Reinvention and revolution are enthusiast stuff.
  Invention and evolution are engineering.
-Erik Naggum http://groups.google.com/group/comp.lang.lisp/msg/6670472eec71d00e

Just getting something to work usually means writing reams of code
  fast, like a Stephen King novel, but making it maintainable and
  high-quality code that really expresses the ideas well, is like
  writing poetry.  Art is taking away.
-- Erik Naggum, comp.lang.lisp



### Mythical Man Moth
I will contend that conceptual integrity is the most important
consideration in system design. It is better to have a system omit
certain anomalous features and improvements, but to reflect one set of
design ideas, than to have one that contains many good but independent
and uncoordinated ideas.

For a given level of function, however, that system is best in which
one can specify things with the most simplicity and
straightforwardness.Simplicity is not enough. Mooers's TRAC language
and Algol 68 achieve simplicity as measured by the number of distinct
elementary concepts. They are not, however, straightforward. The
expression of the things one wants to do often requires involuted and
unexpected combinations of the basic facilities. It is not enough to
learn the elements and rules of combination; one must also learn the
idiomatic usage, a whole lore of how the elements are combined in
practice. Simplicity and straighforwardness proceed from conceptual
integrity. Every part must reflect the same philosophies and the same
balancing of desiderata. Every part must even use the same techniques
in syntax and analogous notions in semantics. Ease of use, then,
dictates unity of design, conceptual integrity.

-- Frederick P. Brooks, Jr.: The Mythical Man-Month. Addison-Wesley,
Reading MA, 1995 (anniversary ed.)

Strachey's first law of programming: Decide what you want to say
before you worry about how you are going to say it.

-- Dana S. Scott: foreword to Joseph E. Stoy's Denotational Semantics:
The Scott-Strachey Approach to Programming Language Theory. MIT Press,
Cambridge MA, 1977

We are all shaped by the tools we use, in particular: the formalisms
we use shape our thinking habits, for better or for worse, and that
means that we have to be very careful in the choice of what we learn
and teach, for unlearning is not really possible.

-- EWD http://www.cs.utexas.edu/users/EWD/transcriptions/EWD13xx/EWD1305.html

When a thing has been said once, it is hard to say it differently
-- Aristotle via Littlewood's miscellany Pg 163.



### Peter Norvig
Taste varies here.  I prefer
        (length>1 (some long expression))
because I *think* its easier to read than
        (let ((temp (some long expression)))
        (and (consp temp) (cdr temp)))
and because I *know* it is more efficient than what would be used otherwise:
        (> (length (some long expression)) 1)
One thing that makes tastes vary is the environment in which one is
served.  I'm used to an editing environment in which, when the cursor is
placed at the "_" in
        (length>1 _ (some long expression))
one automatically sees "length>1 (list): Is this a list of 2 or more elements?"
in the mode line, with no need to have to hit M-., no need to move about
in different buffers, and with the tags table set up for you
automatically.  I agree that reading paper printouts can be hard, but
for online reading, I never had a problem with this style, for my code
or for others.
-- Peter Norvig


At the lowest level there is an element of creativity in much ordinary
conversation.

-- John Littlewood


But I think if a program is well written, there will be something
about its structure that will guide me to various parts of it in an
order that will make some kind of sense. You know, it’s not just what
the program does—there’s a story. There’s a story about how the
program is organized, there’s a story about the context in which the
program is expected to operate. And one would hope that there will be
something about the program, whether it’s block comments at the start
of each routine or an overview document that comes separately or just
choices of variable names that will somehow convey those stories to
you. And one would hope that a good programmer, a really good
programmer, will have given thought to conveying those stories in
addition to the story of what the program actually does.

-- Guy Steele  Coders at Work Pg 338

With TeX I was interacting with hundreds of years of human history and
I didn’t want to throw out all of the things that book designers have
learned over centuries and start anew and say, “Well, forget that
guys; you know, we’re going to be logical now.” In this case, the name
of the game was mostly to take an enormously complicated problem and
find a fairly small set of primitives that would support it. Instead
of having 1,000 primitives, I have 100 primitives or something like
that. But going down to 50 primitives, 10 primitives—which we would do
if we wanted to be mathematically clean—I believe wouldn’t work. The
problem of making books goes too much into the complexity of the
world, which just doesn’t want to be simplified.
-- Donald Knuth Coders at Work Pg 598

Reality is that which, when you stop believing in it, doesn't go away.
-- Philip K. Dick

When I am working on a problem, I never think about beauty. I think
only of how to solve the problem. But when I have finished, if the
solution is not beautiful, I know it is wrong.
-- R. Buckminster Fuller

Nobody should start to undertake a large project. You start with a
small trivial project, and you should never expect it to get large. If
you do, you'll just overdesign and generally think it is more
important than it likely is at that stage. Or worse, you might be
scared away by the sheer size of the work you envision. So start
small, and think about the details. Don't think about some big picture
and fancy design. If it doesn't solve some fairly immediate need, it's
almost certainly over-designed. And don't expect people to jump in and
help you. That's not how these things work. You need to get something
half-way useful first, and then others will say "hey, that almost
works for me", and they'll get involved in the project.

        — Linus Torvalds
(Ha - a prof says Plan 9 was written  by experts and Linux is what his students
aspire to write)


We must decide in each case how much structure to represent in our
tables and how accessible to make each piece of information. To make
such decisions we need to know what operations are to be performed on
the data.
-Pg 238 Knuth Vol 1 Information Structures

Discovering the proper inductive assertion requires a deep
understanding of the program's performance.
- Pg 175 Manna (Mathematical Theory of Computation)


-- D.Knuth, as quoted in Coders at work (19th Nov 2011):
   "But if I’m trying to prove something — a theorem in mathematics —
   instead of proving that it’s correct, it’s easier for me, usually,
   to say, “Well, find a counterexample.” I can get psyched up to find
   a hole in this or explain why it doesn’t work. And then when I
   can’t find any holes, then I see the proof."

   A similar quote is by Robinson, in an article found in a book
   honoring Bledsoe, which basically says "A Proof can be viewed as a
   failed attempt to find a counterexample".

   Knuth goes on to say 'I think it’s just my personality that I like to
   attack things and find errors. My juices are working when I’m
   playing the game as the opponent rather than if I’m just sitting
   there trying to say, “Oh, yeah; now why is this working?”

   More gems from Knuth:
   "But I wish I could also instill in more people the
   love that I have for reading original sources. Not just knowing that so-and-
   so gets credit for doing something, but looking back and seeing what that
   person said in his own words. I think it’s a tremendous way to improve
   your own skills.
   It’s very important to be able to get inside of somebody else’s way
   of thinking, to decode their vocabulary, their notation. If you can
   understand something about the way they thought and the way they made
   a discovery, then that helps you make your own discoveries. I often
   read source materials of what brilliant people have said about this
   stuff in the past. It’ll be expressed in unusual ways by today’s
   conventions, but it’s worth it to me to penetrate their notation and
   to try to get into their idea."

   More:
   "It was just basically the way you solve some kind of an unknown
   puzzle— make tables and charts and get a little more information
   here and make a hypothesis. In general when I’m reading a technical
   paper, it’s the same challenge. I’m trying to get into the author’s
   mind, trying to figure out what the concept is. The more you learn
   to read other people’s stuff, the more able you are to invent your
   own in the future, it seems to me."

-- jwz (Coders at work): haha, check out the comment:
   "So the 3.0 that they had begun working on became 4.0 which, as you
   know, is one of the biggest software disasters there has ever
   been. It basically killed the company. It took a long time to die,
   but that was it: the rewrite helmed by this company we’d acquired,
   who’d never accomplished much of anything, who disregarded all of
   our work and all of our success, went straight into second-system
   syndrome and brought us down."
   haha sounds like AMD is going to suffer a similar fate!

-- Guy Steele (Coders at work):
   "I’d try to present the high-level ideas. The best way to present
   that might be to show a central command-and-control routine with
   the things it dispatches to beneath it. Or, it might be that the
   important thing is to show the data structures first, or the more
   important data structures. The point is to present the ideas in an
   order such that they tell a story rather than just being a pile of
   code thrown together."
-- Q: ... whether your interfaces are good?
   Steele: I usually think about generality and orthogonality. Conformance to
   accepted ways of doing things.
-- Steele:
   "That’s something I learned from Trenchard More and his array
   theory for APL. His contention was that if you took care of the edge
   cases then the stuff in the middle usually took care of itself. Well,
   he didn’t say it that way; I guess that’s the conclusion I draw from
   him.  To turn it around, you want to design the specification of
   what’s in the middle in such a way that it naturally is also correct
   on the boundaries, rather than treating boundaries as special cases."