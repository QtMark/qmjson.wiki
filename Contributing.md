## Contributor Resources

There are a number of ways that a contributor can ask questions, provide feedback, or simply file a bug report. 

**Bug Tracking:** <br>
https://github.com/QtMark/qmjson/issues

**Mailing List:** <br>
https://groups.google.com/forum/#!forum/qtmark

**IRC:** <br>
server: chat.freenode.net (freenode) <br>
port: 6667 <br>
channel: #qtmark

## Forking

Before you can contribute to a QtMark Library, you must fork the repo that you wish to contribute to. GitHub already has great docs on how to fork a repo, make a modification, and create a pull request. If you are not familiar with this process, please read the following before continuing.

https://help.github.com/articles/fork-a-repo <br>
https://help.github.com/articles/using-pull-requests

## Pull Request Requirements

There are two different types of pull requests:

* New Features
* Bug Fixes

### New Features

New features are always welcome. Prior to submitting a pull request, you must provide a Request For Comments (RFC) that outlines what features you plan to add and how you plan to implement said features. 

https://groups.google.com/forum/#!forum/qtmark

The RFC will provide the owners with an opportunity to comment on your planned changes prior to it's development to help reduce the number of modifications that will need to be made to accept the pull request. It is perfectly fine develop the modifications to this library prior to getting an RFC approved, but be forewarned that changes might be required. 

Once the RFC is approved, and the new feature is implemented, make sure that a link to the RFC in the pull request's commit message. 

### Bug Fixes 

When a bug is discovered, a ticket must be opened for the bug, even if a solution to the issue is already implemented. 

https://github.com/QtMark/qmjson/issues

Once an issue is created, please place a link to the issue in the pull request's commit message

### Common Requirements

Whether a pull request is for a new feature, or a bug, the following will be required before a pull request is merged:

* A unit test must exist that exercises the new feature, or bug that is being addressed in the pull request. If a unit test does not already exist, one must be created. 
* Any changes to the API must also provide an update to the documentation for the modified APIs. 
* All code must be formatted using the provided astyle scripts. 
* Travis CI must report success on all test cases prior to approval

To format the code using astyle, use the following:

```
./tools/astyle/linux/run.sh
./tools/astyle/linux/run.sh clean
```

## Commit Message Format

The commit messages are used to generate the change log that is provided with the repo. In order to generate an accurate change log, we request a couple of things:

- Each git commit should be focused. That is to say, please do not solve more than one problem in a single commit. Pull requests are welcome to contain several commits, but the commits themselves should be focused, so that the commit message has real value. 
- If a commit is large, or absolutely must solve more than one problem, please provide a bulleted list of all of the changes that occurred. 

When committing to the repo, please follow the following guidelines:

- Provide a subject, body and resolves section
- Separate subject from body with a blank line
- Limit the subject line to 50 characters
- Capitalize the subject line
- Do not end the subject line with a period
- Use the imperative mood in the subject line
- Wrap the body at 72 characters
- Use the body to explain what and why vs. how
- The last line of the commit should include the following if it resolves a bug: Resolves: <link>

```
Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequenses of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```
