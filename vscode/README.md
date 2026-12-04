# Rocket® COBOL Unit Testing

The Rocket COBOL Unit Testing Framework extension helps COBOL developers plan,
create, run and review unit tests (MFUnit) for programs, sections and paragraphs.

- **[COBOL Testing Assistant](#cobol-testing-assistant)** - the recommended, AI-assisted way to work. Ask in natural
  language or invoke the `/cobol-*` skills to:
  - review a program for testability and get recommended changes to make it easier to test
  - create test plans from a program interface (linkage), section or paragraph
  - create test data for the variables a program, section or paragraph uses
  - create, run and review unit tests, including coverage, stubs, program mocks and EXEC handlers
- **[Running tests in CI/CD](#running-tests-in-cicd)** - run the same build scripts outside VS Code.
- **[`@rocket-testing` chat participant](#deprecated-rocket-testing-chat-participant)** - the original chat interface,
  now deprecated. See that section for how to move to the COBOL testing assistant agent.

---

## Which interface should I use?

| Interface                                      | Use it when                                                                                                                                                         | How                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **COBOL Testing Assistant** (recommended)      | You want to describe the job in your own words, ask follow-up questions, or use a feature that has no skill (running tests, coverage, stubs, mocks, EXEC handlers). | Select it in the chat agent dropdown and ask.        |
| **`/cobol-*` skills**                          | You want a shortcut that starts a focused workflow, such as a test plan or a testability review.                                                                    | Type `/cobol-test-suite datechk.cbl` in chat.        |
| **`@rocket-testing` participant** (deprecated) | You have an existing workflow that still uses it. Move to the assistant or skills before the Local harness is removed in February 2027.                             | See [the migration table](#moving-to-the-assistant). |

## Getting Started

Run **Rocket Unit Testing: Show Getting Started** from the Command Palette.
The welcome page offers the recommended **COBOL Testing Assistant** guide and
the separate, deprecated **Chat Participant** guide.

Already in chat? Type `/cobol-test-help` for a short summary and to open the
guide, optionally at a topic, for example `/cobol-test-help stubs`.

## Requirements

- An active GitHub Copilot subscription is required for AI features or a BYOK configuration
- The minimum version of VC/ED is 9.0.
- This extension is dependent on the [Rocket® COBOL Extension](https://marketplace.visualstudio.com/items?itemName=RocketSoftware.rocket-cobol)
- The build scripts need PowerShell 7 or later (`pwsh`) on Windows. On Linux they need bash 4.3 or
  later and [jq](https://jqlang.org/), which updates test catalogs and scenario annotations.
- The workspace must be trusted. In Restricted Mode the extension still reports on your test
  environment, lists tests and analyses programs, but it will not change settings, write test
  files or run builds.

If you are using a version earlier than 11.0, we recommend setting `rocketUnitTesting.include_common_setup_teardown` to `false` in
your workspace/user settings.

For example:

```json
    "rocketUnitTesting.include_common_setup_teardown": false
```

## COBOL Testing Assistant

In a chat session, select **COBOL Testing Assistant** from the agent
dropdown:

![COBOL Testing Assistant Agent](media/walkthrough_agentic/agentSelect3.png)

or invoke one of the `/cobol-*` skills. The assistant uses the extension's
skills and tools to check setup, review testability, plan or write tests,
generate test data, and run tests.

### Natural language or skills

You can describe what you want in natural language with the assistant selected,
or start a focused workflow by invoking a skill with a `/` command. 

Both use the same tools, so treat the `/cobol-*` skills as shortcuts to the more comprehensive natural-language interface. 

The skills are available whenever chat AI features are enabled, and they work in the Copilot harness (the default) and the Local harness. 

A skill runs in whichever agent is selected, so select **COBOL Testing Assistant** first to get its tool selection and guardrails.

Examples:
- `Create tests for datechk.cbl, including boundary and error cases.`
- `/cobol-test-suite datechk.cbl`

### Available skills

| Skill                    | Description                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| /cobol-test-setup        | Prepares the current workspace for unit testing                                                         |
| /cobol-test-setup-remove | Removes the unit testing tasks and configuration                                                        |
| /cobol-test-basic        | Create a basic unit test for a program, paragraph or section                                            |
| /cobol-test-suite        | Create unit tests for a program, paragraph or section                                                   |
| /cobol-test-plan         | Create a unit test plan for the selected code                                                           |
| /cobol-test-data         | Create unit test data for the selected code                                                             |
| /cobol-testability       | Review a program or selected scope for unit testability                                                 |
| /cobol-test-help         | Show how to use the assistant and open the getting started guide, optionally at a topic such as `stubs` |

Features without a skill, such as listing tests and running them with coverage are available by asking in natural language.

### Choosing what to test

For `/cobol-test-basic`, `/cobol-test-suite`, `/cobol-test-plan`, and `/cobol-test-data`, the assistant uses the active COBOL file or asks you to choose one. If you have not specified a target, it then offers a picker for the program, entry point, section, or paragraph.

Choose PROCEDURE DIVISION for the whole program, or explicitly request the whole
program in your request. Cancelling a picker stops target selection.

![!!](media/walkthrough_agentic/cobolTestPicker.png)

### Getting tests that check the right thing

A test is only as good as its expected values. If you know the business rules,
include them in your request, with worked examples where you can. The assistant
uses them for the test cases and expected values. 

For example:

``` 
/cobol-test-suite calc-discount in orders.cbl. 
Orders of £100.00 or more get 10% off;
£99.99 gets no discount. 
Customer type "S" never gets a discount.
```

```text
/cobol-test-data datechk.cbl. 
Dates before 1900-01-01 and after 2099-12-31 must be rejected.
```

Without rules, the assistant can only take expected values from the code itself.

The resulting tests record what the program currently does, which is useful as a
safety net for changes, but they cannot show that the current behaviour is correct.

The assistant says when this is the case. Check the expected values in the generated tests, particularly at boundaries, before you rely on them.

### Testability review

To review a program without selecting the agent manually, invoke the skill in a
chat, for example:

```text
/cobol-testability datechk.cbl
```

A workspace-relative program path can be followed by a paragraph, section, entry
point, or line range. If no program is named, the active COBOL file is used; if
the program cannot be identified, the assistant asks for it. 

The review does not change source or configuration, and a Markdown report is saved only if requested.

### Rocket COBOL MCP servers

When available, the agent can also use the Rocket COBOL Documentation MCP server
for COBOL and MFUnit references and the Rocket COBOL Language Server MCP server
for symbols, source format, compiler directives, and diagnostics. These servers
are registered by the Rocket COBOL extension; a separate `mcp.json` is not
needed. 

They require a supported Rocket COBOL product version 12.0 or later and
the following Rocket COBOL settings to be enabled (their default):

- `rocketCOBOL.ai.enabled`
- `rocketCOBOL.ai.mcp.coboldocsmcp.autoRegistration`
- `rocketCOBOL.ai.mcp.cobolLanguageServer.autoRegistration`

Use **MCP: List Servers** to check their availability and start them if needed.
The agent is instructed to report missing tools when they are required.

### Tool access and confirmations

The agent's configured tools do not include general-purpose web tools. Terminal
tools are available when needed, and running tests can execute the workspace's
build scripts through the Rocket test tool, so review tool confirmations and
build scripts as appropriate.

## Running tests in CI/CD

The build scripts copied into the test directory can run outside VS Code, so tests created with the extension or the COBOL Testing Assistant can run in a CI/CD pipeline. 

Configure the Rocket COBOL product environment on the runner first, so the compiler and test runner are available.

Run the commands from the test directory:

Linux:

```bash
./bld.sh -a --run -jr
```

Windows or Linux with PowerShell 7:

```powershell
pwsh ./bld.ps1 -All -RunArg -JUnitReport
```

- `-a` / `-All` builds every `*_tci.ini` fixture under the test directory.
- `--run` / `-RunArg` runs the tests after building.
- `-jr` / `-JUnitReport` generates JUnit XML results (`TEST*.xml`) for CI systems that can publish
  JUnit reports. Test results are produced per fixture. 
  
  A failed build or test run makes the script exit with a non-zero status after it finishes processing the remaining fixtures.
- `-trx` / `-TrxReport` generates TRX results by passing `-report:trx` to the test runner. 

  To always produce TRX results for a fixture, set `UseTRXReport=true` in its `*_tci.ini` file instead.
- `-tra` / `--test-runner-arg <arg>` (repeatable, also `--test-runner-arg=<arg>`) passes `<arg>` unchanged to
  the test runner when used with `--run`; without `--run` it is ignored with a warning.
  
  Use it to run only some tests, for example `-tra -trait:smoke`, `-tra -traits:t1,t2`, `-tra -testcase:tc`,
  `-tra -testcases:tc1,tc2` or `-tra -testcases:@tclist`. A relative file name such as `tclist` is relative to the directory of the fixture's `*_tci.ini` file. 
  
  Give each runner argument its own option; it is not usable inside `--argscsv`.

Add `--testcover` on Linux or `-TestCover` with PowerShell to collect coverage reports as well.

Use `--clean` (`-Clean` with PowerShell) with a fixture or `-a` to remove build output instead of building.

It deletes the `.int`, `.gnt`, `.so`, `.dll` and `.idy` files named after the fixture's `ProgramName`, `SrcPath` and `TestFiles`, the test coverage files (`<ProgramName>.tcz`, `.tcf`, the coverage log, `<ProgramName>_tc_cmd.log` and the report directory) and the profile files (`<ProgramName>.ipf` and
`<ProgramName>_prof_cmd.log`). 

Other files, including the `*_tci.ini`, test sources and catalogs, are kept, and no build or test run happens.

Use `-C <directive>` or `--directive <directive>` (repeatable, also `--directive=<directive>`) in either script to pass extra compiler directives, for example `./bld.sh -C bound -C "sourceformat(free)" -a`.

They are passed to `cob` as `-C <directive>` and to `cobol.exe` as plain arguments, after the built-in directives.


### Optional consolidated HTML report

The test directory also contains `build_gen_report.xml`, an Apache Ant build file that collects
`TEST*.xml` files under the test directory and generates a consolidated HTML report. It requires
Apache Ant with its `junitreport` task available:

```sh
ant -f build_gen_report.xml
```

The report is written to `generated-report/html/index.html`, with consolidated XML in `generated-report/xml`. 

Each run removes the previous report first. Run this after the build scripts have generated JUnit XML files.

## Deprecated: @rocket-testing chat participant

> **Deprecated.** Use the [COBOL Testing Assistant](#cobol-testing-assistant) instead.
> VS Code removes the Local harness, the only place chat participants work, in **February 2027**.

The VS Code team has deprecated chat participants (`@participant` integrations):
they are not supported in the Copilot harness, and the Chat Participant API
remains available only for Local harness compatibility. VS Code recommends
replacing them with skills, tools and custom agents, which is what the COBOL
Testing Assistant and the `/cobol-*` skills provide.

### Timeline

| Date                             | Change                                                                   |
| -------------------------------- | ------------------------------------------------------------------------ |
| VS Code 1.143                    | The Copilot harness becomes the default for new agent sessions.          |
| 11 November 2026 (VS Code 1.146) | The Local harness is deprecated. A three-month transition period begins. |
| February 2027                    | The Local harness is removed.                                            |

We expect the `@rocket-testing` chat participant interface to stop working in VS Code when the Local harness is removed.

For the schedule and migration guidance, see:

- [VS Code retires the Local harness in February 2027](https://github.blog/changelog/2026-11-16-vs-code-retires-the-local-harness-in-february-2027/) (GitHub Changelog)
- [The Copilot harness: Building on a shared foundation](https://code.visualstudio.com/blogs/2026/11/18/copilot-harness) (VS Code blog)
- [Chat participants (deprecated)](https://code.visualstudio.com/api/extension-guides/ai/chat)
- [Replace chat participants](https://code.visualstudio.com/docs/agent-customization/migrate-customizations#_replace-chat-participants)

The `@rocket-testing` participant is retained temporarily for existing workflows.
The first time it is used in a session, it shows a deprecation notice, and each
response names the assistant equivalent of the command you used.

### Moving to the testing assistant agent

| Legacy command                    | What it does                                                                   | Skill                      | Or ask in natural language                                       |
| --------------------------------- | ------------------------------------------------------------------------------ | -------------------------- | ---------------------------------------------------------------- |
| @rocket-testing /help             | Show help information and provide access to the `Getting Started Guide`                | `/cobol-test-help`         | Show me how to use the unit testing assistant.                   |
| @rocket-testing /setupTests       | Prepares the current workspace for unit testing                                | `/cobol-test-setup`        | Set up this workspace for Rocket COBOL unit testing.             |
| @rocket-testing /removeTestsSetup | Removes the unit testing tasks and configuration                               | `/cobol-test-setup-remove` | Remove the workspace test configuration, keeping test files.     |
| @rocket-testing /test             | Create a basic unit test for a callable program or from a paragraph or section | `/cobol-test-basic`        | Create one basic test for datechk.cbl                            |
|                                   |                                                                                |                            | Create one basic test for MY-X in datechk.cbl                    |
| @rocket-testing /tests            | Create unit tests for a callable program or from a paragraph or section        | `/cobol-test-suite`        | Create tests for datechk.cbl, including boundary and error cases |
|                                   |                                                                                |                            | Create tests for MY-OTHER-P in datechk.cbl                      |
| @rocket-testing /testPlan         | Create a unit test plan for the selected code                                  | `/cobol-test-plan`         | Plan tests for datechk.cbl.                                      |
| @rocket-testing /testData         | Create unit test data for the selected code                                    | `/cobol-test-data`         | Create a CSV-driven test fixture for datechk.cbl                 |
|                                   |                                                                                |                            | Create a CSV-driven test for MY-PARA in datechk.cbl.             |

The testability review (`/cobol-testability`) is a standalone skill and has no
participant command.

### Using the @rocket-testing chat participant interface

The test, test plan and test data commands can take the name of a paragraph or
section. If no arguments are given, you are prompted for more information.
The `Getting Started Guide`, accessed through the `/help` command, gives you
further information, tips and examples.

### Disabling @rocket-testing

If you are using the agent/skills based approach, you may want to remove the @rocket-testing chat participant interface, so you can cleanly focus on this interface ahead of the local harness removal.

Set `rocketUnitTesting.disableChatParticipant` to hide the participant. The agent
and `/cobol-*` skills remain available.

## Help with the extension

Visit the [Community Forum](https://community.rocketsoftware.com/forums/forum-home?CommunityKey=fc99efc3-3189-48e3-860f-01928efec020) for help with the extension and to discuss this product with other users and Rocket Software product specialists. For help with functionality in the extension that relies on your licensed Rocket COBOL product, you can also contact [Rocket Software Technical Support](https://my.rocketsoftware.com/RocketCommunity/s/contact-us).

Training courses are available via [Courses List](https://learn.rocketsoftware.com/course/index.php?categoryid=111).

## Verifying the Digital Signature

The .vsix package for this extension can be verified using a hosted digital signature. For more details, see [Verifying the Digital Signature of a Rocket Extension for Visual Studio Code](https://github.com/RocketSoftware/AMC-VSCode-extension-signing).
