This Wiki contains documentation about the Coach Standard Language (CSL) project of the CySec Platform.
There are other documentations that might be useful to get more context about the project as a whole:

- [CySec Platform](https://github.com/cysec-platform/cysec-platform/wiki)
- [CySec Translation Tool](https://github.com/cysec-platform/cysec-translation-tool)
- [CySec Coach Maven Plugin](https://github.com/cysec-platform/cysec-coach-maven-plugin)
- [CySec Flatifier](https://github.com/cysec-platform/cysec-flatifier)

# Coach Standard Language

The coach standard language (CSL) is a custom DSL for use with the CySec platform.
The CSL enables coaches to be highly dynamic and intelligent.

The core idea of CSL is that coaches (questionnaires) are not merely a static sequence of questions.
Instead, coach logic (CSL code) can be executed at various different points in the lifetime of a coach.

## What can CSL be used for?

CSL can be used for various different purposes.
The most common use case is hiding and showing questions dynamically.
For example, you could write CSL to hide a number of questions when it's clear from previous answers that
the following questions are not relevant.

Another use case for CSL is to override the next question.
Normally, the platform runs the coach sequentially in the order the questions are defined.
Based on previous answers you could skip some questions or go back to previous questions.

The combination of these two features makes it possible to create highly dynamic coaches.

There's plenty more features than these two, but they are the most important.
There's different ways to interact with the platform, for example to add recommendations, badges or scores.
CSL has different built-in commands to do string manipulation and arithmetic.
This allows the CSL to calculate values based on the answers given by the user.
Values can be stored to variables and the variables are made available to the summary page of a coach.
This means CSL can be used to calculate values that shall be displayed on the summary page.

## When is CSL executed and where does code live?

These are the lifetime moments where coach logic can be executed:

- After answering one specific question
- After any question is answered
- Before any question is answered
- When the coach is initialized

CSL code is written directly in the coach itself.
For CSL code that is specific to one question the code lives directly next to the question in a metadata tag.

The other three global CSL lifetime moments are specified as metadata of the whole coach questionnaire.


