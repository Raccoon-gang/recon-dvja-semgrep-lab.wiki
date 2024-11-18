# Lab1: First contact 

- [Lab1: First contact](#lab1-first-contact)
  - [1.1 Check your installation](#11-check-your-installation)
    - [Prerequisites](#prerequisites)
    - [Troubleshooting Installation Issues](#troubleshooting-installation-issues)
    - [Step 1: Open a Terminal](#step-1-open-a-terminal)
    - [Step 2: Verify SemGrep Installation](#step-2-verify-semgrep-installation)
  - [1.2 Run a sample scan](#12-run-a-sample-scan)
  - [1.3 Explore the CLI](#13-explore-the-cli)
    - [Overview of SemGrep CLI](#overview-of-semgrep-cli)
    - [Core Commands](#core-commands)
    - [1. semgrep scan](#1-semgrep-scan)
      - [Basic Usage](#basic-usage)
      - [Example:](#example)
      - [Use Cases:](#use-cases)
    - [2. semgrep ci](#2-semgrep-ci)
      - [Basic Usage](#basic-usage-1)
      - [Example:](#example-1)
      - [Use Cases:](#use-cases-1)
  - [1.4 Dealing with ignored SemGrep checks](#14-dealing-with-ignored-semgrep-checks)
    - [Filtering out false positives](#filtering-out-false-positives)



## 1.1 Check your installation

In this chapter, we'll walk you through how to verify that SemGrep CLI is properly installed and ready to use on your machine. This is an essential step before using SemGrep for security analysis or custom rule development.

### ⚠️ Prerequisites ⚠️

> * Clone this repository to your local machine or download the source code as `.zip` archive. This will be important for Lab2 and 3.
> * Before proceeding, ensure that you've followed the installation instructions for SemGrep CLI. If you haven't installed it yet, refer to the installation guide specific to your operating system:
>  - [SemGrep Installation Guide](https://semgrep.dev/docs/getting-started/#installation)

Once SemGrep is installed, we can proceed with verifying the installation.

### Troubleshooting Installation Issues

If you encounter issues when running the semgrep command, here are a few troubleshooting steps:

* __Command Not Found Error__: If you get an error saying command not found, it indicates that SemGrep may not be properly installed or is not in your system's PATH. Make sure you followed the installation instructions correctly and try reinstalling SemGrep.
* __Outdated Version__: If you're using an outdated version of SemGrep, consider upgrading to the latest version by running:

```bash
pip install --upgrade semgrep
```

Permissions Issues: If you face permission errors while installing or upgrading, you may need to run the commands with elevated privileges (e.g., by adding sudo on Linux/macOS or running the command prompt as Administrator on Windows).

---

### Step 1: Open a Terminal

The first step is to open your terminal (or command prompt if you're on Windows). The method depends on your operating system:

- **Linux/macOS**: You can open the terminal from the application menu or use a keyboard shortcut (usually `Ctrl + Alt + T`).
- **Windows**: Open the Command Prompt or PowerShell.


### Step 2: Verify SemGrep Installation

To confirm that SemGrep is installed correctly, run the following command in your terminal:

```bash
semgrep --version
```

This command will output the version number of SemGrep installed on your machine. If SemGrep is installed correctly, you should see output similar to this:

```bash
1.91.0
```
Note: The version number may vary depending on the latest version available at the time of installation. As long as the command returns a version number, your installation is successful.

## 1.2 Run a sample scan

To further ensure that SemGrep is functional, let's run a basic scan. SemGrep comes with pre-defined rules that you can use to test your installation. We'll use a simple test file and scan it against a SemGrep rule.

First, create a sample JavaScript file called test.js with the following content:

```javascript
function evilEval(userCode) {
    console.log("Hello, World!");
    eval(userCode);
}
```

Run SemGrep with the following command to scan the file:

```bash
semgrep scan test.js
```

You should see output similar to this:
![](./images/lab1_cli_test_scan.png)


**Congratulations you just ran your first scan!**

## 1.3 Explore the CLI

Now we'll explore the SemGrep CLI and focus on some key commands, particularly `scan` and `ci`. Understanding these commands will help you utilize SemGrep effectively for static code analysis, both in local development and CI/CD pipelines.

> Great starting point is the official [CLI reference](https://semgrep.dev/docs/cli-reference)

### Overview of SemGrep CLI

SemGrep CLI is a powerful tool that allows developers to run static analysis checks on their codebases. It operates by scanning source code files for patterns that match predefined or custom rules. With the CLI, you can tailor your scans to specific files, directories, or even control their behavior in a Continuous Integration (CI) pipeline.

To see all available commands, you can run:

```bash
semgrep --help
```
This will display a list of all supported commands, options, and flags. Let's break down the most commonly used commands with a focus on the difference between `scan` and `ci`.

### Core Commands

Here are the key SemGrep CLI commands that are commonly used:

### 1. semgrep scan
The scan command is the core feature of SemGrep. It is used to scan files and directories against specific rules to detect patterns in your codebase. This command can be used in development environments and is highly configurable.

#### Basic Usage

```bash
semgrep scan --config=<config> <file-or-dir>
```

* __--config__: Specifies the set of rules to apply. You can use built-in rule sets like `p/ci`, or you can specify a custom rule file.
* __<file-or-dir>__: The file or directory you want to scan.

#### Example:

```bash
semgrep scan --config=p/security-audit my-project/
```

This command will run the "security-audit" rule set on the `my-project` directory.

#### Use Cases:

* Running code scans locally during development.
* Applying targeted rule sets to specific files or directories.
* Running static analysis as part of local testing or code reviews.

### 2. semgrep ci
The `ci` command is specifically designed to be used in Continuous Integration (CI) pipelines. It works similarly to `scan`, but it is optimized for CI environments with some additional features that focus on preventing security vulnerabilities and ensuring that scans pass or fail based on policy violations.

#### Basic Usage

```bash
semgrep ci --config=<config> <file-or-dir>
```

The `ci` command shares many of the same options as `scan`, but it has key differences in behavior:

* `Exit Code Sensitivity`: SemGrep will exit with a non-zero status code if any findings are detected, which causes CI pipelines to fail. This ensures that security and policy violations are addressed before code is merged.
* `Rule Packs and Auditing`: By default, it will use rule packs like p/ci that are intended for audit and policy enforcement in CI/CD contexts.


#### Example:

```bash
semgrep ci --config=p/ci my-project/
```

This will run the `p/ci` rule set on the `my-project` directory. If any violations are detected, it will fail the pipeline, making it ideal for automated code quality checks.

#### Use Cases:

* Enforcing security policies or code quality standards during the CI/CD process.
* Automatically failing builds when critical findings are identified.
* Ensuring that code adheres to organizational standards before merging into production.

Now you reached an ideal baseline to sneak peek into the prepared CheatSheet at [SemGrep CheatSheet](cheatsheet.md)

## 1.4 Dealing with ignored SemGrep checks

Time to scan the repository with SemGrep and see what vulnerabilities are present in the codebase. In the first round 
we want to focus solely on the Java codebase. 

```bash
cd src/main/java  
semgrep --config=p/java . 
# What happens if you attach --json or --sarif flag?
```
Now you should find three vulnerabilities in the codebase. What do you think about the vulnerabilities?
Are they real or false positives? 

### Filtering out false positives
To filter out false positives, you can use the `--exclude` flag to ignore specific rules or files. Alternatively, you 
can use comments to suppress specific findings in the codebase. Typeable comments are `// nosemgrep` and `# nosemgrep`. 
Please note that the blank in the comment is important. 

Now we can hunt for another vulnerability in the codebase. 

```bash
semgrep --config=p/java . --disable-nosem  
```

How many vulnerabilities did you find? Did you check the actual codebase for the vulnerabilities?

Suppressing the findings is a good way to filter out false positives. However, it is important to understand that
suppressing findings is also creating a blind spot in the codebase. Therefore, it is important to document the reason 
why the finding is suppressed. Additionally, we recommend to run the scan without the `--disable-nosem` flag once a 
month to check if the suppressed findings are still valid.
