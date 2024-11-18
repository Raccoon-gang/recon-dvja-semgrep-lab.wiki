# Lab2: A rule to find them and rule them all

One of the standout features of SemGrep is the ability to write custom rules tailored to your specific needs and
cover even your unique needs based on your implemented business logic that is unique to your codebase. In this lab, we
will explore how to write custom rules and peek into taint analysis for SemGrep. 
..
- [Lab2: Two rules to rule them all](#lab2-two-rules-to-rule-them-all)
  - [1.1 SemGrep Search Mode](#11-semgrep-search-mode)
    - [How SemGrep’s Default Search Mode Works \& Syntactic Sugar](#how-semgreps-default-search-mode-works--syntactic-sugar)
      - [Key Advantages of Default Search Mode:](#key-advantages-of-default-search-mode)
  - [Let's write our first custom rule!](#lets-write-our-first-custom-rule)
    - [Covering custom business logic](#covering-custom-business-logic)
    - [Writing the custom rule](#writing-the-custom-rule)
    - [Testing the custom rule](#testing-the-custom-rule)
      - [Using the playground](#using-the-playground)


## 1.1 SemGrep Search Mode

The default mode is the `search` mode, that allows you to define patterns that can match structurally equivalent 
code, while being flexible enough to account for minor variations. SemGrep does not require full abstract syntax
tree (AST) matching or regex-based string searches. Instead, it balances simplicity with precision, making it an
ideal choice for developers who want to write custom static analysis rules without dealing with the 
complexity of AST structures.

The default search mode can be thought of as "code-aware" search—it looks at code as structured data
(similar to how a developer understands code), rather than raw text.

### How SemGrep’s Default Search Mode Works & Syntactic Sugar

SemGrep analyzes code based on its language syntax rather than treating it as text. This means you can 
write patterns that match specific programming constructs, while the engine takes care of syntax variations. 

For example, in the default mode, SemGrep can match code across different variable names, whitespace, or minor
syntax differences.

Consider the following Python function:

```python
def greet(name):
    print(f"Hello, {name}")
```

In the default search mode, SemGrep can detect this function even if the variable name is changed or minor
formatting differs. A custom SemGrep pattern like this:

```yaml
patterns:
  - pattern: |
      def $FUNC($PARAM):
          print(f"Hello, $PARAM")
```

will match any function that prints a greeting using `print(f"Hello, ...")`, regardless of what the
variable names or indentation might be. Here, `$FUNC` and `$PARAM` are meta-variables, placeholders that match any 
function name or parameter.

For even more flexibility SemGrep also has implemented the `...` (ellipsis) operator, that is used to match any 
sequence of code in a pattern. This allows you to write flexible rules that can match code blocks where some details
are irrelevant or can vary.

For example, suppose you want to match any function that contains a print() statement, regardless of the other code
inside the function. You can use the ellipsis to represent the parts of the function you don't care about:

```yaml
patterns:
  - pattern: |
      def $FUNC(...):
          print(...)
```

In this pattern:
* `$FUNC` matches any function name.
* `...` represents any sequence of statements before or after the print() or arguments for the function.

This makes `...` a powerful tool when you need flexibility in your rules, allowing for more abstract matches
without worrying about exact code structure or flow.

#### Key Advantages of Default Search Mode:
* __Structural Flexibility__: SemGrep’s default search mode ensures that slight variations in syntax (like changing variable names or spacing) do not affect matching.
* __Ease of Writing Rules__: Writing patterns is intuitive and doesn’t require deep knowledge of AST nodes or complex parsing.
* __Code-Awareness__: SemGrep respects the structure of the code, understanding constructs like functions, loops, and variable declarations, which makes it more reliable than regex for code analysis.

## Let's write our first custom rule!

> ℹ️ Hint: You can either use your IDE or for more visual orientated people, you can use the [SemGrep Playground](https://semgrep.dev/playground) to write and test your rules.

### Covering custom business logic

In order to write a custom rule, we need to understand the business logic of the codebase we are analyzing. For 
our project we are required to work with an UUID generator, that is used to generate unique identifiers. Since 
those unique identifiers are used to identify users, we need to ensure that the UUIDs are generated securely and 
get not leaked within the codebase.

You find the implementation of the UUID generator in the file `SecureClass.java` witin the package `com.appsecco.dvja.models;`. The 
content of the class should look like this:

```java
package com.appsecco.dvja.models;

import java.util.UUID;

public class SecureClass {
    private final String secretUUID;

    public SecureClass() {
        this.secretUUID = UUID.randomUUID().toString();
    }

    /**
     * Retrieve the secret UUID but be careful with it to not leak it publicly!
     * @return The secret UUID as a String and yes this is an awful comment! Go check out http://no-comments.kimminich.de/#/
     */
    public String getSecretUUID() {
        return secretUUID;
    }

    public void performSecureAction() {
        // Perform a secure action with the UUID
        System.out.println("Performing secure action with UUID: " + getSecretUUID());
    }
}
```
> ℹ️ Hint: Remember this `SecureClass.java` code snippet, as we will use it to test our custom rule in the next chapter. 

Based on the code snippet above, we can derive the following requirements for our custom rule:

1. We don't want the SecureClass itself covered by the rule, as it is the intended usage of the UUID.
2. The rule should detect any usage of the `secretUUID` field outside of the `getSecretUUID()` method. Any usage of a public scope should be avoided to prevent leaking the UUID.

### Writing the custom rule
Now toss a coin and decide if you want to use the SemGrep Playground or your IDE to write the rule. Below we will show
case you both ways. But remember also other ways are possible and everything that helps you is the right thing to do.

Since we know our requirements we can start hacking the code. To do so you can now copy this rule into the SemGrep Playground or take a look in `semgrep/uuid_rule.yaml` within your IDE:

```yaml
rules:
  - id: uuid-leak
    languages: [java]
    message: "UUID should not be leaked avoid public access to secretUUID"
    severity: ERROR
    patterns:
      - pattern: |
          public $TYPE $METHOD(...) {
              return this.secureClass.getSecretUUID();
          }
      - pattern-not: |
          private $TYPE $METHOD(...) {
              return this.secureClass.getSecretUUID();
          }
```

To cover you what happens in here, we now break down the rule:
* __id__: The rule is identified as uuid-leak, indicating that its purpose is to detect situations where a UUID may be inadvertently exposed.
* __languages__: The rule applies to Java code only so tighten the scope is a good idea (languages: [java]).
* __message__: If the rule detects a match, it will display the specified message . This message serves as a warning that a UUID, which could be sensitive, is being returned by a public method.
Severity: The severity level is set to ERROR, meaning that the rule considers this a serious issue, possibly indicating a security vulnerability.
* __patterns__: The rule contains two patterns: one to match public methods that return the secretUUID field, and another to exclude private methods that do the same. The rule will trigger an error if it finds a public method that returns the secretUUID field, but not if it finds a private method that does so.

### Testing the custom rule

Now that we have our rule, let's test it against the provided codebase. You can use the following command to run the rule against the codebase:

```bash
# Move to the root directory of the project and enter the /semgrep directory
semgrep --config uuid_rule.yaml ../src/main/java 
```
The output should contain a finding and highlight the line where the rule was violated.:
![](images/lab2_cli_output.png)

#### Using the playground
We can also use the SemGrep Playground to test our rule. You can copy the rule into the playground and test it 
against the provided `SecureClass.java` codebase from above. To check that the rule is not matching our SecureClass 
we can test it like this:
![](images/lab2_playground_negative.png)

Now let's see what happens when the rule is violated. The playground will highlight the lines where the rule was
violated and print out a match. 

![](images/lab2_playground_match.png)

Now it's up to you to decide which way you prefer to write your rules. 



