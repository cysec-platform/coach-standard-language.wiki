# Coach & Platform interaction

This document aims to describe how the CSL interacts with the Coach and the platform.

## AbstractLib

Generally, CSL is DSL for CySec platform coaches.
It being a DSL means that it's taylor made for this purpose.
That's why CSL makes it very easy for coaches to run CSL logic.
There's an abstract class called `AbstractLib` in the CSL project.
It serves as a superclass for `CoachLibrary` implementations.
Developers of a coach can simply extend the `AbstractLib` class in their coach library and this should be enough
to enable CSL execution in this coach.

The `AbstractLib` class registers hooks for executing CSL logic.
It also implements methods for the platform to get information about the coach.
For example, it implements a method to get the next question.
It is important that `AbstractLib` provides this functionality because CSL logic can modify the next question and this
is the mechanism through which this information is communicated with the platform.

## Logic Runner

Generally, developers can simply just inherit from the `AbstractLib` class as describe above.
However, if they want more control they can manually call the `LogicRunner`.
The logic runner is an interface through which users of CSL can interact with CSL relatively easily.
It manages parsing the logic, and it provides a simple method to run CSL logic.

## Executor Context

The executor context is pretty much what it sounds like.
It holds information that is relevant for CSL-execution that should be preserved across multiple executions.
For example, variables, recommendations, scores and so on.
By default, the logic runner uses one context per coach.
This means that all state such as variables is preserved over the entire lifetime of a coach.
