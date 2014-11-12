# Git Learning Resources
* These really easy [tutorials from Atlassian](https://www.atlassian.com/git/tutorials)
* Great comprehensive documentation at [git-scm.com](http://git-scm.com/doc), has books, references, and video tutorials.
* [Git Magic](http://www-cs-students.stanford.edu/~blynn/gitmagic/) explains how git works like it's magic (no need to explain how it works on the inside, just what it does).
 

# Git Tips
1. Pull with rebase instead of merge: `git pull --rebase`.
Because branch merges in git are recorded with a merge commit, they are supposed to be meaningful—for example, to indicate when a feature has been merged to a release branch. However, during a regular daily workflow where several team members sync a single branch often, the timeline gets polluted with unnecessary micro-merges on regular git pull. Rebasing ensures that the commits are always re-applied so that the history stays linear.
2. Set up your terminal prompt to display git status and stuff like Brandon Keepers (he shows how [here](https://t.co/5y0jQTyl58)).
3. Set up aliases for common/long commands to save time.
4. Try `git log --graph --decorate --branches=*` to graph out all commits and show all branches (make this into an alias).
5. Check out [hub](https://hub.github.com/) for epic ways to use github from the git command line.
6. Use git-completion script so your terminal auto-completes git commands. More tips [here](http://git-scm.com/book/en/v1/Git-Basics-Tips-and-Tricks)