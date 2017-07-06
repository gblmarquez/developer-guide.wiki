# Commit Messages

Please format commit messages as follows ( [based on this excellent post](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) ):

	Summarize change in 50 characters or less
	
	Provide more detail after the first line. Leave one blank line below the
	summary and wrap all lines at 72 characters or less.
	
	If the change fixes an issue, leave another blank line after the final
	paragraph and indicate which issue is fixed in the specific format
	below.
	
	Fix #42

Also do your best to factor commits appropriately, i.e not too large with unrelated things in the same commit, and not too small with the same small change applied N times in N different commits. If there was some accidental reformatting or whitespace changes during the course of your commits, please rebase them away before submitting the PR.

If you need you can use a "tag" in the commit to specify the project, feature or module you are working on, take a look on some samples:

	[beer-song] Implement first generic verse test
	[api-core] Refactor first generic verse test
	[accountant-mgmt] Fix first generic verse test