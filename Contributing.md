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

Before you can contribute to a QtMark Library, you must fork the repo that you wish to contribute to. GitHub already has great docs on how to fork a repo, make a modification, and create a pull request. If you are not familiar with this process, please read the following before continuing:

https://help.github.com/articles/fork-a-repo <br>
https://help.github.com/articles/using-pull-requests

## Pull Request Requirements

There are two different types of pull requests:

* New Features
* Bug Fixes

### New Features

Prior to submitting a pull request for a new feature, you must provide a Request For Comments (RFC) that outlines what features you plan to add and how you plan to implement said features. Please post this RFC to the QtMark Google Group for comments:

https://groups.google.com/forum/#!forum/qtmark

The RFC will provide the maintainers with an opportunity to comment on your planned changes prior to it's development to help reduce the number of modifications that will need to be made to accept the pull request. It is perfectly fine to develop the modifications to this library prior to getting an RFC approved, but be forewarned that changes might be required. 

Once the RFC is approved, and the new feature is implemented, make sure that a link to the RFC is in the pull request's commit message. Typically, a commit message would contain a "Resolves:" section. In the case of a new feature, please use "RFC:" instead. The link that is provided should be from Google Groups.  

### Bug Fixes 

When a bug is discovered, a ticket must be opened for the bug, even if a solution to the issue is already implemented. Please file the bug under:

https://github.com/QtMark/qmjson/issues

Once an issue is created, please place a link to the issue in the pull request's commit message using "Resolves:".

### Astyle Formatting

All pull requests must be styled using astyle. Since new versions of astyle generate different formatting, we provide an astyle script that grabs the currently used version of astyle, compiles it, and uses it to format the source code. To use this script, run the following:

```
./tools/astyle/linux/run.sh
./tools/astyle/linux/run.sh clean
```

### Commit Message Format

We use each commit message to generate the change log that is provided with this repo. In order to generate an accurate change log, we request a couple of things:

- Each git commit should be focused. That is to say, please do not solve more than one problem in a single commit. Pull requests are welcome to contain several commits, but the commits themselves should be focused, so that each commit message has real value. 
- If a commit is large, or absolutely must solve more than one problem, please provide a bulleted list of all of the changes that occurred. 
- Sign off all commits using --signoff

When committing to the repo, please apply the following guidelines:

- Provide a subject, body and resolves/rfc section
- Separate subject from body with a blank line
- Limit the subject line to 50 characters
- Capitalize the subject line and do _not_ end with a period
- Wrap the body at 72 characters
- Use the body to explain what and why vs. how

The following provides an example

```
Fixed bug with linking to QtGui

The original implementation of the QtMark JSON library contained
convenience functions for QRect, QSize, QPoint and QColor. These
functions however required that the end user linked against 
QtGui, even if this code was not being used. These APIs were 
removed from the library, and a second library was created so 
that this functionality can optionally be used instead. In 
summary:

- Convenience functions were removed from qmjson
- A new library (qmjsongui) was added 
- Unit tests were updated

Resolves: https://github.com/QtMark/qmjson/issues/1
```