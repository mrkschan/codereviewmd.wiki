Find below the reason(s) behind each checklist items.

* Features should be Heroku friendly.

  Obvious. This project is powered by Heroku.

* Use early return as much as possible, and use it for negative case.

  Early returns avoid deeply nested code block. And, hopefully improve readability.

* All external inputs are validated (including data obtained from partner APIs).

  Human input would have mistakes, so as APIs written by human.

* Error or failure cases are handled.

  Noone likes crash or blue screen of death. Catch them all and provide recovery instruction if possible.

* Provide actionable error message as much as possible.

  `2016-01-01T00:00:00 index.js:line 56 ENAMETOOLONG`. What can you do with this error log if you're the user?

* Unit test friendly interface and unit test included.

  Unit tests do two things: (1) testing, and (2) documents the function usage, inputs and outputs.
  If a function is hard to test, it could be hard to use as well.


.