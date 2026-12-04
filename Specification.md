<html>
<body>
<!--StartFragment--><h1><span>Natura Language Specification 0.3</span></h1><h2><span>A Descriptive Programming Language</span></h2><p><strong><span>Version:</span></strong><span> 0.3 Draft</span><br><strong><span>Status:</span></strong><span> Initial Language Specification</span><br><strong><span>Language:</span></strong><span> English</span><br><strong><span>Design Philosophy:</span></strong><span> Describe what should happen.</span></p><div><hr></div><h1><span>Part I — Language Philosophy</span></h1><h2><span>1. Introduction</span></h2><p><span>Natura is a descriptive, general-purpose programming language designed to express computational logic through natural English.</span></p><p><span>Rather than requiring programmers to write a sequence of rigid commands, Natura allows them to describe entities, properties, relationships, rules, and actions.</span></p><p><span>The language aims to combine:</span></p><ul><li><p><span>Natural English expressions</span></p></li><li><p><span>Deterministic program execution</span></p></li><li><p><span>Flexible syntax</span></p></li><li><p><span>Strong semantic analysis</span></p></li><li><p><span>Hybrid type inference</span></p></li><li><p><span>AI-assisted development</span></p></li><li><p><span>Platform-independent execution</span></p></li></ul><h2><span>2. Fundamental Principles</span></h2><h3><span>2.1 Descriptive Expression</span></h3><p><span>Programs should describe what exists, what is expected, and what should happen.</span></p><h3><span>2.2 Semantic Precision</span></h3><p><span>Every valid program must have a deterministic interpretation.</span></p><p><span>Natural language flexibility must never introduce unpredictable execution.</span></p><h3><span>2.3 Flexible Syntax</span></h3><p><span>Multiple approved English expressions may represent the same semantic operation.</span></p><h3><span>2.4 Deterministic Execution</span></h3><p><span>AI assistance may help interpret source code, but executable programs must be represented in a deterministic intermediate form.</span></p><h3><span>2.5 Gradual Explicitness</span></h3><p><span>Programmers may rely on automatic inference or provide explicit declarations whenever precision is necessary.</span></p><div><hr></div><h1><span>Part II — Basic Syntax</span></h1><h2><span>3. Source Code Structure</span></h2><p><span>Natura source code consists of semantic statements and declarations.</span></p><p><span>Punctuation is optional where sentence boundaries remain unambiguous.</span></p><p><span>Example:</span></p><pre><code><span>The temperature is 25 degrees

The humidity is 60%

The air conditioner is turned off</span></code></pre><p><span>Blank lines improve readability but do not independently terminate semantic scopes.</span></p><h2><span>4. Identifiers</span></h2><p><span>Identifiers represent entities, variables, properties, tasks, and other named elements.</span></p><p><span>Examples:</span></p><pre><code><span>temperature
student
student records
highest score
registration date</span></code></pre><p><span>Names may contain multiple words.</span></p><p><span>A name must be distinguishable from ordinary descriptive text through its syntactic role and semantic context.</span></p><h2><span>5. Literals</span></h2><p><span>Natura supports the following fundamental values:</span></p>
Type | Example
-- | --
Integer | 18
Decimal | 25.5
Text | "Hello, world!"
Boolean | true / false
Null | nothing
List | [10, 20, 30]

<p><span>Additional literal types may include dates, times, durations, and structured values.</span></p><h2><span>6. Statements</span></h2><p><span>Statements describe facts, declarations, assignments, queries, or operations.</span></p><p><span>Examples:</span></p><pre><code><span>Tom is 18 years old.

The temperature is 25 degrees.

The system is currently active.</span></code></pre><p><span>A statement must be semantically interpretable without relying on arbitrary assumptions.</span></p><div><hr></div><h1><span>Part III — Semantic Core</span></h1><h2><span>7. Entities</span></h2><p><span>An Entity represents an identifiable thing.</span></p><p><span>Entities may represent:</span></p><ul><li><p><span>People</span></p></li><li><p><span>Objects</span></p></li><li><p><span>Places</span></p></li><li><p><span>Organizations</span></p></li><li><p><span>Events</span></p></li><li><p><span>Abstract concepts</span></p></li><li><p><span>Software resources</span></p></li></ul><p><span>Example:</span></p><pre><code><span>Tom is a student.

The school is an organization.

Registration is an event.</span></code></pre><p><span>An entity may have a unique identity independent of its properties.</span></p><h2><span>8. Properties</span></h2><p><span>Properties describe characteristics or values associated with entities.</span></p><p><span>Example:</span></p><pre><code><span>Tom's age is 18.

Tom's score is 95.

The school's name is "Central High School".</span></code></pre><p><span>Properties may be mutable or immutable.</span></p><p><span>A property can be explicitly declared:</span></p><pre><code><span>Tom's age is an Integer.

Tom's age cannot be changed after registration.</span></code></pre><h2><span>9. Relationships</span></h2><p><span>Relationships describe connections between entities.</span></p><p><span>Example:</span></p><pre><code><span>Tom belongs to Class A.

Class A belongs to the school.

Every student belongs to a class.</span></code></pre><p><span>Relationships may be one-to-one, one-to-many, or many-to-many.</span></p><h2><span>10. Rules</span></h2><p><span>Rules describe conditions under which facts are considered true.</span></p><p><span>Example:</span></p><pre><code><span>A student passes when their score is at least 60.

A student receives an award when their score is above 95.</span></code></pre><p><span>Rules are distinct from actions.</span></p><p><span>A rule does not automatically imply that an external operation should occur.</span></p><h2><span>11. Actions</span></h2><p><span>Actions describe operations that change state or interact with the external environment.</span></p><p><span>Example:</span></p><pre><code><span>Create a new student account.

Send a welcome message.

Save the registration date.</span></code></pre><p><span>Actions may have side effects and must be distinguishable from ordinary factual descriptions.</span></p><h2><span>12. Constraints</span></h2><p><span>Constraints define conditions that must remain satisfied.</span></p><p><span>Example:</span></p><pre><code><span>A student's score must be between 0 and 100.

Every student must have a unique identification number.

A bank account cannot have a negative balance.</span></code></pre><p><span>Constraints may be checked during compilation, execution, or both.</span></p><div><hr></div><h1><span>Part IV — Language Constructs</span></h1><h2><span>13. Variable Declaration and Assignment</span></h2><p><span>Natura supports implicit declarations.</span></p><pre><code><span>The age is 18.

The name is "Tom".</span></code></pre><p><span>Explicit declarations are also supported.</span></p><pre><code><span>The age is an Integer, initially 18.</span></code></pre><p><span>Assignments to existing properties use expressions such as:</span></p><pre><code><span>Set the age to 19.

The age becomes 19.</span></code></pre><p><span>The exact distinction between initialization, assignment, and state transition is enforced by semantic analysis.</span></p><h2><span>14. Conditions</span></h2><p><span>Conditions may be expressed descriptively.</span></p><pre><code><span>A student passes when their score is at least 60.

A student fails when their score is below 60.</span></code></pre><p><span>Conditional actions:</span></p><pre><code><span>If the student passes
    Add them to the successful students list.

Otherwise
    Record the failure.</span></code></pre><p><span>The conditional scope is determined by semantic structure, not indentation alone.</span></p><h2><span>15. Tasks</span></h2><p><span>Tasks represent reusable computational operations.</span></p><p><span>Example:</span></p><pre><code><span>Task: Calculate the average score

The input is a collection of scores.

The result is the total score divided by
the number of scores.</span></code></pre><p><span>Task invocation:</span></p><pre><code><span>Calculate the average score using these scores.</span></code></pre><p><span>Tasks may accept multiple inputs and return one or more results.</span></p><h2><span>16. Queries</span></h2><p><span>Queries retrieve information from the program's data model.</span></p><p><span>Examples:</span></p><pre><code><span>Find all students whose scores are above 90.

Which student has the highest score?

How many students passed?

Find the average score of Class A.</span></code></pre><p><span>Queries should return typed values or collections.</span></p><h2><span>17. Collections</span></h2><p><span>Natura supports common collection types.</span></p><p><span>Example:</span></p><pre><code><span>The students are [Tom, Alice, Jack].

The scores are [85, 92, 76].</span></code></pre><p><span>Collection operations:</span></p><pre><code><span>Find every student who passed.

Add Alice to the students list.

Remove Jack from the students list.

Sort the scores from highest to lowest.</span></code></pre><h2><span>18. Iteration</span></h2><p><span>Iteration describes repeated operations.</span></p><pre><code><span>For every student in the class

    Calculate their final score.

    Record their result.</span></code></pre><p><span>Other supported forms:</span></p><pre><code><span>Repeat 10 times.

Continue until the task is complete.</span></code></pre><p><span>The precise iteration behavior must be defined by the semantic representation.</span></p><h2><span>19. Events</span></h2><p><span>Events describe behavior triggered by occurrences.</span></p><p><span>Example:</span></p><pre><code><span>Whenever a new student registers

    Create a student account.

    Record the registration date.

    Send a welcome message.</span></code></pre><p><span>Event handlers must define their trigger, execution scope, and error behavior.</span></p><h2><span>20. Time and Scheduling</span></h2><p><span>Natura should support time-based descriptions.</span></p><p><span>Example:</span></p><pre><code><span>The report is generated every morning.

Send a reminder three days before the deadline.

Run the cleanup task at midnight.</span></code></pre><p><span>Scheduling expressions must resolve to explicit time and timezone semantics.</span></p><div><hr></div><h1><span>Part V — Type System</span></h1><h2><span>21. Type Inference</span></h2><p><span>Types are inferred whenever sufficient information is available.</span></p><pre><code><span>The age is 18.

The name is "Tom".

The scores are [85, 92, 76].</span></code></pre><h2><span>22. Explicit Types</span></h2><p><span>Programmers may explicitly specify types.</span></p><pre><code><span>The age is an Integer.

The name is Text.

The scores are a List of Integers.</span></code></pre><h2><span>23. Custom Types</span></h2><p><span>Custom types describe structured entities.</span></p><pre><code><span>A Student is a person with:

    a name
    an age
    a score
    an enrollment status</span></code></pre><h2><span>24. Type Constraints</span></h2><p><span>Types may include restrictions.</span></p><pre><code><span>The score is an Integer between 0 and 100.

The age is a positive Integer.</span></code></pre><p><span>Invalid values must be rejected or handled according to the declared error policy.</span></p><h2><span>25. Type Conversion</span></h2><p><span>Safe conversions may occur implicitly.</span></p><p><span>Ambiguous or potentially lossy conversions require explicit expressions.</span></p><p><span>Example:</span></p><pre><code><span>Convert the age into Text.</span></code></pre><div><hr></div><h1><span>Part VI — Scope and References</span></h1><h2><span>26. Semantic Scope</span></h2><p><span>Semantic scopes define which declarations, variables, and statements belong together.</span></p><p><span>Scopes may be introduced by:</span></p><ul><li><p><span>Task declarations</span></p></li><li><p><span>Entity definitions</span></p></li><li><p><span>Event handlers</span></p></li><li><p><span>Conditional structures</span></p></li><li><p><span>Collection operations</span></p></li><li><p><span>Explicitly defined blocks</span></p></li></ul><p><span>A scope must have a determinable boundary.</span></p><p><span>Indentation is primarily a readability convention and must not be the sole source of semantic meaning.</span></p><h2><span>27. Contextual References</span></h2><p><span>Natura supports contextual references.</span></p><p><span>Example:</span></p><pre><code><span>Tom is a student.

He is 18 years old.

His score is 95.</span></code></pre><p><span>Pronouns must resolve to an unambiguous entity.</span></p><p><span>If multiple possible references exist, the compiler must request clarification or report an error.</span></p><h2><span>28. Explicit References</span></h2><p><span>Programmers may always use explicit entity names.</span></p><pre><code><span>Tom's score is 95.</span></code></pre><p><span>Explicit references take precedence over inferred references.</span></p><div><hr></div><h1><span>Part VII — Expressions and Logic</span></h1><h2><span>29. Arithmetic</span></h2><p><span>Natura supports:</span></p><pre><code><span>The total is the price plus the tax.

The difference is the final score minus the initial score.

The area is the length multiplied by the width.

The average is the total divided by the count.</span></code></pre><p><span>Standard mathematical notation may also be used where appropriate.</span></p><h2><span>30. Comparisons</span></h2><p><span>Supported comparisons include:</span></p><ul><li><p><span>Equal to</span></p></li><li><p><span>Not equal to</span></p></li><li><p><span>Greater than</span></p></li><li><p><span>Less than</span></p></li><li><p><span>At least</span></p></li><li><p><span>At most</span></p></li><li><p><span>Between</span></p></li></ul><p><span>Example:</span></p><pre><code><span>The score is at least 60 and at most 100.</span></code></pre><h2><span>31. Logical Operations</span></h2><p><span>Natura supports:</span></p><ul><li><p><span>AND</span></p></li><li><p><span>OR</span></p></li><li><p><span>NOT</span></p></li></ul><p><span>Example:</span></p><pre><code><span>A student qualifies when their score is above 90
and their attendance is above 95%.</span></code></pre><p><span>Operator precedence must be explicitly defined.</span></p><p><span>Parentheses may be used to eliminate ambiguity.</span></p><div><hr></div><h1><span>Part VIII — Errors and Safety</span></h1><h2><span>32. Compilation Errors</span></h2><p><span>The compiler must identify:</span></p><ul><li><p><span>Undefined references</span></p></li><li><p><span>Ambiguous expressions</span></p></li><li><p><span>Invalid types</span></p></li><li><p><span>Unresolved scopes</span></p></li><li><p><span>Invalid operations</span></p></li><li><p><span>Unsatisfied compile-time constraints</span></p></li></ul><h2><span>33. Runtime Errors</span></h2><p><span>Runtime errors include:</span></p><ul><li><p><span>Missing resources</span></p></li><li><p><span>Invalid external responses</span></p></li><li><p><span>Division by zero</span></p></li><li><p><span>Failed operations</span></p></li><li><p><span>Unexpected state changes</span></p></li></ul><h2><span>34. Error Handling</span></h2><p><span>Natura should support descriptive error handling.</span></p><p><span>Proposed syntax:</span></p><pre><code><span>Try to retrieve the weather information.

If the request fails

    Record the error.

    Use the previously saved weather information.</span></code></pre><p><span>The final exception-handling syntax remains subject to further specification.</span></p><div><hr></div><h1><span>Part IX — AI Assistance</span></h1><h2><span>35. AI Assistant Responsibilities</span></h2><p><span>The AI assistant may:</span></p><ul><li><p><span>Interpret non-standard expressions</span></p></li><li><p><span>Suggest equivalent syntax</span></p></li><li><p><span>Detect possible ambiguities</span></p></li><li><p><span>Explain compiler errors</span></p></li><li><p><span>Suggest corrections</span></p></li><li><p><span>Help generate standard Natura code</span></p></li></ul><h2><span>36. Execution Restrictions</span></h2><p><span>The AI assistant must not silently alter executable program semantics.</span></p><p><span>AI-generated interpretations must be validated and converted into deterministic program representations.</span></p><p><span>Previously validated programs must remain executable without an AI connection.</span></p><div><hr></div><h1><span>Part X — Compiler Architecture</span></h1><h2><span>37. Compilation Pipeline</span></h2><p><span>The proposed architecture is:</span></p><ol start="1"><li><p><span>Source Code Processing</span></p></li><li><p><span>AI-assisted Interpretation</span></p></li><li><p><span>Lexical and Syntactic Analysis</span></p></li><li><p><span>Semantic Analysis</span></p></li><li><p><span>Scope and Reference Resolution</span></p></li><li><p><span>Type Checking</span></p></li><li><p><span>Intermediate Representation Generation</span></p></li><li><p><span>Execution or Compilation</span></p></li></ol><h2><span>38. Intermediate Representation</span></h2><p><span>All accepted surface expressions must map to a unified internal representation.</span></p><p><span>Different natural English expressions with equivalent meanings should produce equivalent semantic structures.</span></p><h2><span>39. Runtime Independence</span></h2><p><span>The runtime must not require an AI model to interpret already validated program instructions.</span></p><div><hr></div><h1><span>Part XI — Design Principles and Open Questions</span></h1><p><span>The following areas require additional specifications before Natura 1.0:</span></p><ol start="1"><li><p><span>Exact semantic scope boundaries.</span></p></li><li><p><span>Temporal semantics and historical states.</span></p></li><li><p><span>Mutability and immutable values.</span></p></li><li><p><span>Function composition and return semantics.</span></p></li><li><p><span>Concurrency and asynchronous execution.</span></p></li><li><p><span>Memory and resource management.</span></p></li><li><p><span>Module and package systems.</span></p></li><li><p><span>Security and permissions.</span></p></li><li><p><span>Standard library design.</span></p></li><li><p><span>Formal grammar and parser implementation.</span></p></li><li><p><span>AI interpretation protocols.</span></p></li><li><p><span>Backward compatibility and versioning.</span></p></li></ol><p><span>These are recognized design areas, not yet finalized language features.</span></p><div><hr></div><h1><span>Appendix A — Complete Example</span></h1><pre><code><span>A Student is a person with:
    a name
    an age
    a score between 0 and 100

A student passes when their score is at least 60.

A student receives an award when their score is above 95.

Task: Register a new student

The input is a student's name and age.

A new student is created with an initial score of 0.

Their enrollment status is active.

The new student is added to the student records.

The result is the newly created student.

Task: Generate a class report

The input is a collection of students.

The report contains:
    the total number of students
    the average score
    the highest score
    the number of students who passed

The report is returned to the caller.

Whenever a student's score changes

Their result is recalculated.

If the student passes
    Their status is recorded as passed.

If the student receives an award
    They are added to the award list.</span></code></pre><div><hr></div><p><strong><span>Natura 0.3 — End of Draft Specification</span></strong></p><p><em><span>Describe the world. Define its rules. Let computation follow.</span></em></p><!--EndFragment-->
</body>
</html>