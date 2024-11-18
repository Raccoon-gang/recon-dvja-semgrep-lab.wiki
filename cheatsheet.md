# Cheat sheet for mastering SemGrep CLI

- [Cheat sheet for mastering SemGrep CLI](#cheat-sheet-for-mastering-semgrep-cli)
  - [Key Differences Between scan and ci](#key-differences-between-scan-and-ci)
      - [Exit Code Behavior](#exit-code-behavior)
      - [Default Rule Sets](#default-rule-sets)
  - [Additional CLI Options](#additional-cli-options)
  - [SemGrep Rule Writing Cheat Sheet](#semgrep-rule-writing-cheat-sheet)
  - [SemGrep Patterns \& Metavariables](#semgrep-patterns--metavariables)
      - [Explanation of Metavariables](#explanation-of-metavariables)
      - [Ellipsis Operator (`...`)](#ellipsis-operator-)
  - [Best Practices for Using Taint Mode](#best-practices-for-using-taint-mode)


## Key Differences Between scan and ci

Although `scan` and `ci` share much of the same functionality, their intended use cases differ significantly, and so do some of their behaviors:

| Feature               | `scan`                                    | `ci`                                       |
|-----------------------|-------------------------------------------|--------------------------------------------|
| **Use Case**           | Local development and manual testing      | Automated CI/CD pipelines                  |
| **Exit Codes**         | 0 regardless of findings                  | Non-zero exit code if findings are present |
| **Rule Packs**         | Any rule set (custom or predefined)       | Defaults to `p/ci`, optimized for pipelines|
| **Speed Optimization** | Default scanning speed                    | Optimized for faster execution in CI       |
| **Policy Enforcement** | Not strict by default                     | Strict enforcement (fails on findings)     |


#### Exit Code Behavior
* __scan__: By default, the scan command will always exit with a 0 exit code, even if there are findings. This makes it suitable for local development where you don’t want the scan to block or fail your workflow.
* __ci__: On the other hand, the ci command will exit with a non-zero exit code if any findings are detected, which will cause the CI pipeline to fail. This is critical in CI/CD processes where you want to prevent insecure or non-compliant code from being deployed.

#### Default Rule Sets
* __scan__: You can specify any custom or predefined rule set when running scan. This allows more flexibility for developers to run specific rule sets they want to check.
* __ci__: The ci command is optimized for production, using rule sets like p/ci that are specifically designed for policy enforcement, security, and code quality in CI/CD pipelines.

## Additional CLI Options

Here are a few important options that are relevant to both scan and ci commands:

* __--include__: Limit the files to be scanned by SemGrep. You can specify file patterns (e.g., --include *.py to scan Python files only).
* __--exclude__: Skip certain files or directories. For example, --exclude node_modules/ can be used to avoid scanning dependency files.
* __--json__: Output results in JSON format, useful for integration with other tools or scripts.
* __--config__: Specify the rule set to use. This can be a local rule file, a URL pointing to a rule set, or one of SemGrep’s predefined rule packs like p/ci.
* __--disable-nosem__: Disable the NoSem feature, which allows you to skip certain rules or files from being scanned. If applying this option as it is it will ignore all suppression flags and scans everything.
* __--no-issues__: Suppress all issues output, useful for running scans silently without any output.
* __--no-annotations__: Suppress all annotations output, useful for running scans silently without any output.

## SemGrep Rule Writing Cheat Sheet

| **Component**      | **Description**                                                                 | **Example**                                                                                                                   |
|--------------------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `id`               | A unique identifier for the rule.                                                | `id: python-sql-injection`                                                                                                    |
| `languages`        | Specifies the programming languages the rule applies to.                        | `languages: [python]`                                                                                                         |
| `message`          | The message shown when the rule finds a match.                                   | `message: "Potential SQL injection vulnerability"`                                                                             |
| `severity`         | Defines the severity level of the finding (`INFO`, `WARNING`, `ERROR`).          | `severity: ERROR`                                                                                                             |
| `patterns`         | Main section containing patterns to match, exclude, or modify.                  | See below for specific patterns.                                                                                              |
| `pattern`          | Defines a code pattern to match in the source code.                              | `pattern: $VAR = request.args.get(...)`                                                                                       |
| `pattern-either`   | Matches if one of the listed patterns is found.                                  | `pattern-either: [pattern1, pattern2]`                                                                                        |
| `pattern-regex`    | Matches using a regular expression.                                              | `pattern-regex: "\\bpassword\\b"`                                                                                             |
| `pattern-not`      | Excludes specific patterns from being matched.                                   | `pattern-not: private $TYPE $METHOD(...)`                                                                                     |
| `pattern-sources`  | Defines the sources of tainted data for taint tracking.                          | `pattern-sources: $USER_INPUT = request.args.get(...)`                                                                        |
| `pattern-sinks`    | Defines the sinks (dangerous operations) where tainted data should not reach.    | `pattern-sinks: cursor.execute($QUERY)`                                                                                       |
| `pattern-sanitizers`| Defines functions that sanitize or validate tainted data.                      | `pattern-sanitizers: escape_sql($QUERY)`                                                                                      |
| `taints`           | Establishes a taint flow from source to sink.                                    | `taints: - source: $USER_INPUT sink: $QUERY`                                                                                  |
| `metavariable`     | A placeholder for matching any type, method, or value.                           | `$VAR`, `$METHOD`, `$TYPE`, etc.                                                                                              |
| `metadata`         | Additional information about the rule (e.g., categories, tags).                  | `metadata: { category: security, tags: [sql, injection] }`                                                                    |
| `example`          | Provides code snippets that the rule should match or ignore.                     | `example: code: "cursor.execute(f'SELECT * FROM users WHERE id={user_id}')"`                                                  |
| `fix`              | Suggests how to fix the matched code (used for automatic remediation).           | `fix: cursor.execute("SELECT * FROM users WHERE id=%s", (user_id,))`                                                          |
| `strict`           | Ensures that the rule matches patterns exactly (without ignoring whitespace).    | `strict: true`                                                                                                                |

## SemGrep Patterns & Metavariables 

| **Pattern/Metavariable** | **Description**                                                                 | **Example**                                                                                                                   |
|--------------------------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `$VAR`                   | Matches any variable. Can be used to generalize variable names.                  | `pattern: $VAR = request.args.get(...)` (matches any variable assigned from a request)                                         |
| `$FUNC`                  | Matches any function name. Useful for detecting function calls.                  | `pattern: $FUNC(...)` (matches any function call regardless of name)                                                          |
| `$OBJ`                   | Matches any object or class instance.                                            | `pattern: $OBJ.$METHOD()` (matches any method call on any object)                                                             |
| `$METHOD`                | Matches any method name.                                                         | `pattern: $OBJ.$METHOD()` (matches any method call, regardless of method name)                                                |
| `$FIELD`                 | Matches any field or property name.                                              | `pattern: $OBJ.$FIELD` (matches any field or property access on any object)                                                   |
| `$TYPE`                  | Matches any type or class name.                                                  | `pattern: $TYPE $VAR = new $TYPE()` (matches variable instantiation with any type)                                            |
| `$EXPR`                  | Matches any expression.                                                          | `pattern: if ($EXPR)` (matches any expression inside an if statement)                                                         |
| `$ARGS`                  | Matches any argument list (e.g., function parameters).                           | `pattern: $FUNC($ARGS)` (matches any function call with any arguments)                                                        |
| `$RET`                   | Matches the return value in a return statement.                                  | `pattern: return $RET;` (matches any return value)                                                                            |
| `...`                    | Ellipsis operator that matches "any code" in between, allowing flexible matches. | `pattern: $FUNC(...);` (matches any function call with any number of arguments)                                               |

#### Explanation of Metavariables

- **$VAR**: Use this to match any variable in code. It’s a placeholder for any variable name.
- **$FUNC**: Matches any function name, useful when you want to detect function calls but don’t care about the function name itself.
- **$OBJ**: Represents any object or class instance, allowing you to write rules that apply to any object regardless of its name or type.
- **$METHOD**: Matches any method name, making it useful for detecting calls to methods on objects.
- **$FIELD**: Stands in for any field or property, often used when you’re looking for field accesses.
- **$TYPE**: Matches any class or type. It’s particularly useful when writing rules that deal with object creation or type checking.
- **$EXPR**: Represents any expression. This can be useful for detecting control flow (e.g., inside if statements) without specifying what the condition is.
- **$ARGS**: Captures any argument list passed to functions or methods, enabling pattern matching for function calls with varying argument counts.
- **$RET**: Matches the return value in return statements, allowing rules to target specific return patterns.

#### Ellipsis Operator (`...`)

The ellipsis (`...`) operator is used to match **any code in between** specific patterns. This makes it very flexible for matching different structures of code where the details in between are not important. It can match method arguments, statements, or other code blocks.

__Ellipsis Operator Usage Examples__:

- **Matching any arguments passed to a function**:
  ```yaml
  pattern: $FUNC(...);
  ```
This matches any function call regardless of the number of arguments or their types.

- **Matching code inside a function or method**: 
  ```yaml
  pattern: |
    public $TYPE $METHOD(...) {
      ...
    }
  ```
This matches any method body for a public method, ignoring the specific contents.
- **Detecting potential code injections**:
  ```yaml
  pattern: cursor.execute(...);
  ```
This matches all instances of cursor.execute(), no matter the arguments passed, to detect potential SQL injections.

## Best Practices for Using Taint Mode

1. __Define Your Sources and Sinks Clearly__: Accurately identifying where tainted data originates and how it can be used is key to writing effective Taint Mode rules. Make sure your patterns capture all the relevant sources and sinks in your application.
2. __Use Sanitizers to Reduce False Positives__: Without sanitizers, Taint Mode could generate a lot of false positives. Ensure that any valid sanitization or validation methods used in your codebase are properly defined in your rules.
3. __Start with Common Vulnerabilities__: Focus on critical vulnerabilities like SQL injection, XSS, and command injection when writing your initial Taint Mode rules. These vulnerabilities are often the easiest to exploit and can have the most severe consequences.
4. __Test and Iterate__: Taint Mode rules may require some tweaking to fit the specifics of your application. Test your rules thoroughly and refine them based on the results to ensure they detect real vulnerabilities without generating too many false positives.