# Practical Examples

This document includes a few examples for how CSL is being practically used in real projects.

## Manipulating the next question

```csl
isSelected("q1010oND") : checkJurisdiction : {
  setHidden("q7998", FALSE);
  setNext("q7998");
};
TRUE : checkJurisdiction : {
  setHidden("q1110", FALSE);
  setNext("q1110");
};
```

This example was taken from a question logic block.
Whenever the Question q1010 is being answered this logic is executed.
The logic checks whether the answer "ND" was chosen and if so it hides it shows question q7998
Otherwise it shows question q1110.

## Globally manipulating question visibility

Another approach to manage what questions are visible or hidden is to include global question logic.
The following example was taken from a global question logic section in a coach that inquires the use about
transport protocols.

```csl
equals(getParentArgument(), "https") : protocolSelection : {
    set("showTlsQuestions", TRUE); // Show TLS questions
    setMHidden("q8600", "q8700", FALSE); // Show HTTP questions
    setMHidden("q8300", "q8600", TRUE); // Hide everything else
    setMHidden("q8700", "q9999", TRUE); // Hide everything else
    
    // Show HTTP auth questions if auth is selected, otherwise not
    setMHidden("q8610", "q8700", not(isSelected("q8600o1")));
    
    // Show bearer questions if basic is enabled
    // TODO: Does this make sense?
    setHidden("q8611", not(isSelected("q8610oBasic")));
    
    // Shows questions which are specific to TLSv1.3
    setMHidden("q8211", "q8230", not(isSelected("q8200oTLS13")));
};
```

The coach is a subcoach so it can access its parent argument using the `getParentArgument()` command.
The logic checks whether the subcoach is asking questions about the HTTPS protocol.
If so, it shows the questions that belong to HTTP/HTTPS and hides everything else.
Note the use of commands in the arguments of `setHidden` and `setMHidden` command calls.
By using the result of a BOOL-returning command we can conditionally hide/show questions without using the line construct.


## Computing complex value based on question answers

```csl
and(
    get("dataPrivacy"),
    equals(get("jurisdiction"), "CH"),
    or(
      isSelected("q1120oCN"),
      isSelected("q1120oJP"),
      isSelected("q1120oIN"),
      isSelected("q1120oKR"),
      isSelected("q1120oND"),
      isSelected("q1220oCN"),
      isSelected("q1220oJP"),
      isSelected("q1220oIN"),
      isSelected("q1220oKR"),
      isSelected("q1220oND")
    )
): isThirdCountryDataTransferCH : {
    arrayAdd("thirdCountryDataTransfer","CH", TRUE);
};
```

This example shows how CSL can be used to perform complex computations on the users answers to questions.
In this case variable values and question answers are logically combined to decide whether to add a country to an array.

Note that the computation is based on variable values computed beforehand and the result of the computation is the
modification of a variable.
No questions are shown or hidden and the questions flow is not modified.
This is a common pattern in more complex coaches.
To facilitate more complex logic one uses variables to store intermediate values and share computation state across
multiple questions.

