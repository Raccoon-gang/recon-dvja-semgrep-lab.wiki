# Lab3: Tainted love

- [Lab3: Tainted love](#lab3-tainted-love)
  - [Key Concepts of Taint Mode](#key-concepts-of-taint-mode)
    - [Source(( \<-))](#source--)
    - [Sink (( -\>))](#sink---)
    - [Sanitizer](#sanitizer)
    - [Taint Flow](#taint-flow)
  - [Understanding Taint Mode based on a example](#understanding-taint-mode-based-on-a-example)
    - [How to Create a Taint Mode Rule](#how-to-create-a-taint-mode-rule)
      - [Rule Breakdown](#rule-breakdown)
    - [Adding a Sanitizer](#adding-a-sanitizer)
  - [Taint Mode in Action](#taint-mode-in-action)
    - [Identifying the Vulnerability](#identifying-the-vulnerability)
    - [Writing a Taint Mode Rule](#writing-a-taint-mode-rule)
      - [Rule Breakdown](#rule-breakdown-1)
    - [Testing the Rule](#testing-the-rule)

Taint Mode in SemGrep enables developers to trace the flow of potentially untrusted data through their code,
identifying whether that data could reach a vulnerable sink (a location in the code where dangerous operations might 
be performed) without proper sanitization.

A "taint" is untrusted data—often user input—that could introduce a security vulnerability if mishandled. 
By tracing this data from source to sink, SemGrep's Taint Mode allows for the detection of potential security
issues such as:

* SQL Injection
* Cross-Site Scripting (XSS)
* Command Injection


Like in the Taint Analysis, the Taint Mode is designed to model the flow of data between:

* __Sources (( <-))__: Where the untrusted or tainted data originates.
* __Sinks (( ->))__: Where the data could be used in a dangerous operation.
* __Sanitizers__: Methods or functions that clean or validate the data, ensuring it is safe before it reaches a sink.

## Key Concepts of Taint Mode

### Source(( <-))
A source is any part of the code where tainted (untrusted) data is introduced. This could be user input from an HTTP 
request, form data, environment variables, or file reads. Sources are typically vulnerable because attackers can 
manipulate them. Allowing an attacker to control a source without proper validation or sanitization can lead to 
security vulnerabilities based on injection.

__Examples of sources__:
* `$_POST['username']` in PHP (user input from a form)
* `req.body` in Node.js (user input from a POST request)
* `request.args.get()` in Python (HTTP request parameters)


### Sink (( ->))
A sink is a location in the code where data can be processed in a potentially dangerous way. If tainted data reaches a
sink without being sanitized, it can result in a security vulnerability. Sinks are often functions that execute 
commands, process database queries, or render output in web pages.

__Examples of sinks__:
* `eval()` in Python or JavaScript (evaluates strings as code)
* `cursor.execute()` in SQL queries (runs a database query)
* `document.write()` in JavaScript (inserts content into a web page)

### Sanitizer
Sanitizers are methods or processes that clean or validate tainted data before it reaches a sink. If data is passed 
through a sanitizer, it can be considered safe for use in sinks. For example, a SQL query can be made safe through 
parameterized queries or prepared statements, and HTML can be sanitized to prevent XSS attacks.

__Examples of sanitizers__:

* `htmlspecialchars()` in PHP (sanitizes HTML to prevent XSS)
* `escape()` or `safe_load()` in Python (escapes special characters in SQL queries)
* `sanitizeHTML()` in JavaScript (cleans up HTML before rendering)
 
### Taint Flow
Taint flow is the movement of data from a source to a sink. Taint Mode tracks this flow, identifying when tainted 
data is passed through the code and reaches a sink without being sanitized.


## Understanding Taint Mode based on an example
Taint Mode allows you to define custom rules that trace data flows from sources to sinks and determine whether 
sanitizers have been applied. SemGrep uses these rules to analyze your code for dangerous data flows and potential
security vulnerabilities.

### How to Create a Taint Mode Rule
A Taint Mode rule consists of three key sections:
* __pattern-sources__: Defines where the tainted data originates.
* __pattern-sinks__: Specifies where the data could lead to a vulnerability.
* __pattern-sanitizers__: Describes the functions that clean or validate the data.

Here’s an example of a basic Taint Mode rule that detects SQL injection vulnerabilities in Python:
```yaml
rules:
  - id: python-sql-injection
    languages: [python]
    message: "Potential SQL injection"
    severity: ERROR
    patterns:
      - pattern-sources:
          - $USER_INPUT = request.args.get(...)
      - pattern-sinks:
          - cursor.execute($QUERY)
    taints:
      - source: $USER_INPUT
        sink: $QUERY
    metadata:
      category: security
```
#### Rule Breakdown
1. __pattern-sources__: The rule defines a source where tainted data originates. In this case, `$USER_INPUT` is 
   extracted from an HTTP request parameter using `request.args.get()`. This user input is marked as a `source`of tainted data.
   ```bash
   $USER_INPUT = request.args.get(...)
   ```
2. __pattern-sinks__: The rule identifies a sink where the tainted data could lead to a vulnerability. The sink is 
   `cursor.execute($QUERY)`, where `$QUERY` is the SQL query that could be vulnerable to SQL injection. This is marked as a 
`sink` because using a tainted data directly in a query could lead to an SQL injection vulnerability.

   ```bash
   cursor.execute($QUERY)
   ```
3. __taints__: The taints section links the source `($USER_INPUT)` to the sink `($QUERY)`. SemGrep will trace the flow 
   of data from the source to the sink and flag any cases where the tainted data reaches the sink without being sanitized.
   
   ```yaml
   taints:
     - source: $USER_INPUT
       sink: $QUERY
   ```

### Adding a Sanitizer
To reduce false positives, you can define sanitizers—functions or methods that clean or validate tainted data. Here’s an 
example where a SQL query is considered safe if it’s passed through the `escape_sql()` function before reaching the sink:

```yaml
rules:
  - id: python-sql-injection-with-sanitizer
    languages: [python]
    message: "Potential SQL injection"
    severity: ERROR
    patterns:
      - pattern-sources:
          - $USER_INPUT = request.args.get(...)
      - pattern-sinks:
          - cursor.execute($QUERY)
      - pattern-sanitizers:
          - escape_sql($QUERY)
    taints:
      - source: $USER_INPUT
        sink: $QUERY
    metadata:
      category: security
```

Here, `escape_sql()` acts as a sanitizer. If the user input is sanitized with this function, the taint flow will not be
flagged as a vulnerability, reducing false positives. You can define multiple sanitizers in the `pattern-sanitizers` section 
to cover different sanitization methods and also changes in your codebase. 

But be aware, SemGrep will not check if the sanitizer is correctly implemented or if it is a valid sanitizer. It will only 
check for it's presence. Therefore, it is important to ensure that the sanitizers you define are effective in cleaning or 
validating the data. To get you covered on this we recommend to write tests for your sanitizers to ensure they work as 
expected. To generate some ideas what to test, you can take a look at the 
[OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) or the 
[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/index.html). If you are still not sure we recommend to 
get in touch with Team Zak McCracken or Team Recon to get help in scheduling a Penetration Test.

## Taint Mode in Action
Now that you understand the basics of Taint Mode and how to create custom rules, let’s see it in action. As in the previous 
Lab you can do this either from the Playground or your IDE. For simplicity, we will use the Playground in this example.

For this example, we will use a Java code snippet that contains a potential security vulnerability. The code snippet   
can be found in the `/src/main/java/com.appsecco/dvja/services/CookieService` directory of the project. 
The code snippet is as follows:

```java
package com.appsecco.dvja.services;

import java.util.Base64;

public class CookieService {
    private String cookie;

    public void storeCookie(String base64Cookie) {
        byte[] decodedBytes = Base64.getDecoder().decode(base64Cookie);
        this.cookie = new String(decodedBytes);
    }

    public String getCookie() {
        return this.cookie;
    }
}
```

Can you spot the vulnerability in the code snippet? If not, don't worry! We will guide you through the code. 

### Identifying the Vulnerability
In the `CookieService` class, the `storeCookie` method decodes a Base64-encoded cookie and stores it in the `cookie` field 
without any validation or sanitization. The `getCookie` method then returns the decoded cookie to the caller. This code
contains a potential security vulnerability because it fails to validate the input data before processing it. An attacker  
could manipulate the input to inject malicious content into the cookie, leading to security issues such as XSS or
insecure deserialization. 

Insecure deserialization is a vulnerability where an attacker can manipulate serialized objects to execute arbitrary code
on the server. This can lead to serious security breaches, data leaks, and other malicious activities. To prevent this
vulnerability, it is essential to validate and sanitize input data before processing it. 

An old but still scary example of insecure deserialization is the Apache Struts vulnerability that led to the Equifax data
breach in 2017. The vulnerability allowed attackers to execute arbitrary code on Equifax's servers, resulting in the theft
of sensitive data from millions of users. This incident highlights the importance of secure coding practices and the need
to prevent vulnerabilities like insecure deserialization in your applications. Additional there was also a tool called
[ysoserial](https://github.com/frohoff/ysoserial) that was used to exploit such a vulnerability. If you want to learn more
we can recommend to take a look at this video from John Hammond [All-Army Cyberstakes! Ysoserial EXPLOIT - Java Deserialization](https://www.youtube.com/watch?v=GjwduwSltNU&ab_channel=JohnHammond).


### Writing a Taint Mode Rule
Since we now know the vulnerability in the code snippet, we can write a Taint Mode rule to detect similar issues in our
codebase. The rule should trace the flow of tainted data from the `storeCookie` method to the `getCookie` method and flag
any cases where the data is processed without proper validation or sanitization.

To write the rule, we need to define the sources, sinks, and sanitizers in the code snippet. Here's a basic Taint Mode rule
that detects potential insecure deserialization vulnerabilities in Java:

```yaml  
rules:
  - id: unsafe-deserialization
    languages: [java]
    message: "Unsafe deserialization detected"
    metadata:
       cwe: "CWE-502: Deserialization of Untrusted Data"
       owasp: "A8:2017-Insecure Deserialization"
       description: "This rule detects potential insecure deserialization vulnerabilities in Java code."
    severity: ERROR
    mode: taint
    taint:
       sources:
          - pattern: |
               Base64.getDecoder().decode(...)
       sinks:
          - pattern: |
               new String(...)
```

#### Rule Breakdown

1. __sources__: The rule defines a source where tainted data originates. In this case, `Base64.getDecoder().decode(...)` 
   decodes a Base64-encoded input, which is marked as a source of tainted data. This source could be manipulated by an 
   attacker to inject malicious content into the application.

   ```bash
   Base64.getDecoder().decode(...)
   ```
2. __sinks__: The rule identifies a sink where the tainted data could lead to a vulnerability. The sink is `new String(...)`, 
   where the decoded input is converted to a string without any validation or sanitization. This is marked as a sink
    because processing tainted data directly without validation can lead to insecure deserialization vulnerabilities.
    
    ```bash
    new String(...)
    ```
3. __taint__: The `taint` section links the source to the sink, tracing the flow of data from the source to the sink.
    If the tainted data reaches the sink without being sanitized, the rule will flag it as a potential vulnerability.
    
    ```yaml
    taints:
        - source: $BASE64_COOKIE
          sink: new String(Base64.getDecoder().decode($BASE64_COOKIE))
    ```

Did you spot the metadata section? This section is used to provide additional information about the rule, such as the
associated CWE (Common Weakness Enumeration) and OWASP Top 10 category. This information helps you to understand the
nature of the vulnerability and its potential impact on the application. The provided metadata therefore makes it easier
to get a grasp on the actual weakness and the potential impact if SemGreps finds a vulnerability.
   
### Testing the Rule
Now that we have written the Taint Mode rule, we can test it on the code snippet to see if it detects the insecure
deserialization vulnerability. You can run the rule in the SemGrep Playground or your IDE to analyze the code and identify
potential security issues. If the rule detects the vulnerability, it will display an error message indicating the presence
of insecure deserialization in the code.

To do so you now can test the rule in the Playground using the following link[SemGrep Playground](https://semgrep.dev/playground). 
Since we covered the advanced mode in the previous lab we now use the structure view to craft and test the rule.

1. Add a new empty rule
   ![](images/lab3_add_empty_rule.png)
2. Copy the source code from your IDE into the `test code` section within the playground
   ![](images/lab3_copy_test_code.png)
3. Time to leave the default `search mode` and entering the `taint mode`
   ![](images/lab3_switch_to_taint_mode.png)
4. Add Rule Info to provide context to the rule.
   To copy & paste:
   * Rule ID: `unsafe_deserialization_java`
   * Language: `Java`
   * Message: `Unsafe deserialization detected`
   ![](images/lab3_rule_context.png)
5. Let's build the rule.
   ![](images/lab3_add_source_pattern.png)
   To copy & paste:
   * pattern-source: `Base64.getDecoder().decode(...)`
   * pattern-sink: `new String(...)`
   ![](images/lab3_add_source_sink.png)
6. Time to test the rule and check the result
   ![](images/lab3_run_rule.png)
   and here is our scan result:
   ![](images/lab3_yay_matched.png)

# 🚀Congratulations, you've done the basics and hope you feel prepared to go down the rabbit hole in the last lab where you finally can bring all the things into action with your own code base.

