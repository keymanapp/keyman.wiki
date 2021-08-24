The keyman repository has a bot @keymanapp-test-bot which watches all pull
requests and issues, and tracks user testing requirements for the pull request.

**Note:** the workflow for issues is almost identical to that for pull requests,
except for two things: (a) the bot will not label or add comments to issues that
have no `# User Testing` comment, and (b) there is no concept of checks for an
issue. The rest of this document will talk about pull requests, because that is
where we expect the majority of user testing to take place.

# Introduction
 
Any time a pull request is opened, edited, or a comment added, the bot reviews
the body of the pull request (the initial comment), and all subsequent comments
in order to determine the current state of user testing for the pull request.

A developer will add a `# User Testing` section, in a specific parseable format,
anywhere in any comment in the pull request, with a set of tests and
instructions for those tests. 

A tester will follow the instructions for the tests and report on the result of
each test in subsequent comments. Tests can be run multiple times; the final
test result reported determines the state of the test.

The bot will collect the set of tests from the `# User Testing` section, and
review subsequent comments in the pull request to determine the state of each
test along with test notes. It will create and maintain a single 
`# User Test Results` comment which reflects the *current* state of the user 
testing in the pull request.

The bot will add or remove the following two labels as required:

* `user-test-required`: The pull request has tests that need to be completed.
  Once each test has a result, this label is removed. Any time a test is
  re-opened, the label is automatically re-added.
  
* `user-test-missing`: The pull request does not yet have any tests defined.

Alongside this, the bot will also issue a check on the most recent commit in the
pull request reflecting the state of user testing.

It is also possible to issue bot commands to control the behavior of the bot.

## Playground

To experiment with user testing workflows, use https://github.com/keymanapp/keymanapp-test-bot-playground
(Hint: press <kbd>.</kbd> on that page to open the GitHub Visual Studio Code web editor for the repository,
where you can make new branches and pull requests; see the status bar in the editor to create branches)

## Example

This is a short example of a single test and test result.

User testing section:

```markdown
# User Testing

* TEST_BUTTON_IS_ROUND: make sure that the button is round, not square.

In the main screen, look at the button and make sure it is now a pleasing
round shape, instead of the previously grevious square shape.
```

Test run:

```markdown
* TEST_BUTTON_IS_ROUND: PASSED I found the button to be pleasingly round

It was so much nicer on my eyes without the sharp 90 degree corners.
```

## Test Properties

A test can have the following properties:

* An identifier, e.g. `TEST_BUTTON_IS_ROUND`. The identifier must start with
  `TEST_`.
* An optional short description, e.g. `make sure that the button is round, not
  square.`
* An optional longer set of instructions, e.g. `In the main screen, look at the
  button and make sure it is now a pleasing round shape, instead of the
  previously grevious square shape.`
* A state, managed by the bot, one of:
  * `OPEN`: the test has not yet been run (or is awaiting re-test)
  * `PASSED`: the test passed...
  * `FAILED`: the test failed
  * `BLOCKED`: the tester was not able to run the test due to external factors
  * `UNKNONWN`: a test state that we probably shouldn't use.

Each test run has the following properties:

* The identifier of the test.
* The state, one of the above states, e.g. `PASSED`
* An optional one line summary, e.g. `I found the button to be pleasingly round`
* An optional longer set of notes, e.g. `It was so much nicer on my eyes without
  the sharp 90 degree corners.`

# Instructions for Developers

## Requesting user tests

Each pull request should have a section titled `# User Testing`. This can be
placed in the initial comment or in any subsequent comment, but must come before
any actual test results. It is fine to edit this section and add, remove or
modify tests, and the bot will cope (modifying tests will not change existing
results of the test -- so if you really need to do this, consider renaming the
test).

* Hint: if you want to note that the tests are not ready for consumption, you 
  could throw an emoji into the `# User Testing` title: `# 🚧 User Testing`, 
  which will cause the parser to ignore the whole user testing section.

A test should be formatted as follows:

```markdown
* `TEST_ID`: `description`

`instructions`
```

* The `TEST_ID` should should be a unique identifier for this test, using
  characters `A-Z`, `0-9`, `_`, `-` and `.`, and starting with `TEST_`.
* The `description` should be a single line description of the test.
* If necessary, additional `instructions` can be included on subsequent lines.
  If the instructions are long, consider collapsing them with a detail/summary
  section: `<details><summary>Steps</summary> detailed steps</details>`.
* Each test must start on a new line.

All tests must be defined in a single comment.

Each test will have an initial state of `OPEN`.

## Retesting

To request that any or all tests be re-run (e.g. you pushed a new commit that
impacts the test), you can add a control command which the bot will process:

```markdown
@keymanapp-test-bot retest [all|TEST_ID...]
```

A comment can have other content as well as the control command.

If no parameter is passed to the `retest` command, or `all` is passed, then all
tests will be re-opened and marked as `OPEN`.

(You could also re-open a test by using `TEST_ID: OPEN` but it is clearer to use
the bot command, and the bot command may do other cool things in the future).

## Skipping user tests

If a pull request does not require user testing, then make a control command to
the bot:

```markdown
@keymanapp-test-bot skip
```

The comment can have other content as well as the control command.

# Instructions for testers

* Each test result must start on a new line.
* You can record multiple test results in a single comment, or you can record
  test results across multiple comments.
* Test results should be formatted as follows:

  ```markdown
  * `TEST_ID`: `STATE` `summary`

  `notes`
  ```

* The state can be `OPEN`, `PASSED`, `FAILED` or `BLOCKED`.
* The `summary` should be a one line note about how the test went
* If necessary, the `notes` content can contain additional detail about the
  test, including images, etc. You can choose to collapse the content if you
  wish using the `<details><summary>Notes</summary> details...</details>` 
  pattern.
* Remember that later comments override earlier ones, so if you test twice,
  just add the second result in a later comment -- don't edit your earlier
  one.
