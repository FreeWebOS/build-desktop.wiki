### The contribution process

* For big changes, the contributor communicates with the project via [mailing lists](http://mailman.openwebosproject.org/mailman/listinfo) or [jira tickets](http://jira.openwebosproject.org) to get feedback before submitting code
* Contributor adds the [Open webOS DCO signoff](http://www.openwebosproject.org/governance/dco) to each commit message during development
* Contributor makes a github pull request
* Maintainer conducts code review, verifies DCO signoff, and asks for adjustments from contributor as necessary
* Maintainer merges the commits into the repo and closes the pull request

### During review the maintainer will:

* Look to see that your signoff is in all your commit messages, including format, and presence of real name and real email address
* If you are someone entirely new to the project, they may get in touch with you via the contact information you have provided
* If there are anomalies such as inconsistent name or email address between signoffs, they may ask you to clarify
* This process may take some time, since we may conduct testing, and there may be concurrent activity on the same repos which must be checked for merge conflicts, architectural issues, etc.

### What you will see once your pull request has been reviewed and accepted:

* Your commits will be merged onto the master branch, with your SHA-protected signoff included
* The maintainer’s identity who accepted your pull request will be recorded in the merge
* The pull request will be closed
* Congrats, your contribution is in !

### If you forget to put the DCO signoff into your commit messages before creating the pull request:

Here’s one way to fix it up:

* Create a topic branch (git checkout)
* Fetch the changes you want (git pull)
* Commit again, with the signoff

(This assumes you’re the only person who has made commits within the set you’re submitting, since this will not change your existing commits, only add an additional one)

If you'd like to discuss what's required, please join us on the [openwebos-general mailing list](http://mailman.openwebosproject.org/mailman/listinfo/openwebos-general), starting with searching the archives on this topic (e.g. google "site:mailman.openwebosproject.org dco signoff").