### The contribution process

* For big changes, the contributor communicates with the project via [mailing lists](http://mailman.openwebosproject.org/mailman/listinfo) or [jira tickets](http://jira.openwebosproject.org) to get feedback before submitting code
* Contributor adds the [Open webOS DCO signoff](http://www.openwebosproject.org/governance/dco) to each commit message during development -- see the link for format and meaning
* Contributor makes a github pull request
* Maintainer conducts code review, verifies DCO signoff, runs tests and asks for adjustments from contributor as necessary
* Maintainer merges the commits into the repo and closes the pull request

### Criteria for making a pull request

* Contributor has verified that their changes do not break any of the builds
* Contributor has provided or updated unit tests, if there is an existing unit test structure for any of the components affected
* If there is no unit test structure, the contributor has thoroughly tested their changes manually, and can describe the results
* Code is in the style of the code that surrounds it
* Contributor has followed the "commit guidelines" at
    http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Commit-Guidelines


### During review the maintainer will:

* Look to see that your signoff is in all your commit messages, including format, and presence of real name and real email address
* If you are someone entirely new to the project, they may get in touch with you via the contact information you have provided
* If there are anomalies such as inconsistent name or email address between signoffs, they may ask you to clarify
* This process may take some time, since we may conduct testing, and there may be concurrent activity which must be checked for merge conflicts, architectural issues, etc.

### What you will see once your pull request has been reviewed and accepted:

* Your commits will be merged onto the master branch, with your SHA-protected signoff included
* The maintainer’s identity who accepted your pull request will be recorded in the merge
* The pull request will be closed
* **Congrats, your contribution is in !**

### If your existing pull request contains commits that don't have the signoff:

One way you can fix this:

* assuming noone has forked from your fork, or you don't mind breaking them
* use "rebase -i" to edit the existing commit messages (google it)
* open a new pull request with the fixed commits
* close the existing pull request, with a comment showing the new one that it's superceded by

If you'd like to discuss what's required, please join us on the [openwebos-general mailing list](http://mailman.openwebosproject.org/mailman/listinfo/openwebos-general), starting with searching the archives on this topic (e.g. google "site:mailman.openwebosproject.org dco signoff").