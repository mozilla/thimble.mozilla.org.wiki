So, you'd like to contribute to Thimble - that's great. Here are a few steps to get you started.

1. Familiarize yourself with the Repos



## Get to know both repositories

Thimble it made up of two parts, each with a separate repository. The Thimble repo has the homepage as well as all of the UI above the actual editor windows. The Brackets repo contains the editor. Go ahead and check them out, the README.md file in each repo contains the instructions on how to get your local development environment up and running.

* [Thimble](https://github.com/mozilla/thimble.mozilla.org/)
* [Brackets](https://github.com/mozilla/brackets/)

## Find a good first bug

Now that you've got your environment up and running, look through the issues in each repo to find a good starter issue. We've used the **Good First Bug** label to indicate which issues are a good place to start. Have a look...

* [Thimble - Good First Bugs](https://github.com/mozilla/thimble.mozilla.org/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+bug%22)
* [Brackets - Good First Bugs](https://github.com/mozilla/brackets/issues?q=is%3Aopen+is%3Aissue+label%3A%22Good+First+Bug%22)

#### Claim an issue for yourself

Once you've found a bug that you are interested in working on...

* Leave a comment indicating that you want to work on the issue
  * We'll assign you and add a **Assigned to Contributor** label
  * This lets everyone know the issue is being worked on and someone won't take it on at the same time
* Take one issue at a time
* If someone has claimed an issue but it seems like they've stopped working on it, leave a comment asking them if it's okay to take over the work
* If you decide to stop working on the issue you took, let us know in the issue

## Working on your issue

When you begin working to solve the issue in your local environment, do the work in a new branch that references the issue number or problem that you are solving.

* For example ``remix-button-not-showing``

##Check your indentation

Many first-time contributors run into problems when indenting the code, often mixing spaces and tabs. Our general convention to use spaces. A good guideline is to follow the conventions of the code that you are editing.

**In your editor**
* There is a setting like **Show Invisible Characters**. Turn it on and you'll be able to see the difference between tab and space characters.
* You can pick the type of ``tab`` you want to use: choose ``Spaces``

Also make sure the last line of the files you are working on ends with a **line-break**.

## Getting help

You'll probably need when working on your issue, and there are a few ways to do that. You can...

* Leave a comment in the issue and use the ``@name`` syntax ask for someone's help specifically
* Join [Mozilla Foundation Chat](https://chat.mozillafoundation.org/)
  * Once you create an account go to the [Thimble Channel](https://chat.mozillafoundation.org/mozilla/channels/thimble)

## Submitting a Pull Request

Once you've got a solution to the issue in your local environment, you'll want to make a Pull Request so that we can merge your changes. Here are some guidelines...

* Give the Pull Request a descriptive title
  * Good - ``Fixing Remix Button Not Showing - Issue 1332``
  * Bad - ``Issue 1332``
* In the description
  * Describe the problem you are solving
  * Describe how the person reviewing your Pull Request can get your solution to work
* Include a ``Fixes #1332`` message in the  Pull Request description
  * When the Pull Request is merged, this automatically closes the associated issue
* Review the **Files Changed** tab in the Pull Request viewer to make sure only the changes you intended have made it in to the Pull Request



 
