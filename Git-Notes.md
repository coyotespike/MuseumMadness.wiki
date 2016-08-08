## Git Example Worfklow
Here is an example workflow.  

I wonder whether you've pushed any changes to our repo. I run `git fetch` so
that my `origin/master` gets updated. Then I run `git status`, which will tell
me (a) if I have any new changes locally that haven't been committed, (b) if
`origin/master` is ahead of my `master` because you've made changes, or (c) if everything is up-to-date.

Suppose you have actually sent some changes. Then I see that my `master` is one
or two commits behind `origin/master`. I run `git diff origin/master master` to
compare the two. I like what I see, so I run `git merge origin/master master`,
and now I am up to date.

If I had already known that I wanted to accept whatever changes were in the
remote repo, I could have just run `git pull` to do both `fetch` and `merge`.

Now I am ready to work. I run `git checkout my-branch`, or if it's a new branch,
`git checkout -b my-new-branch`. When I open a file from the shell with this new
branch, I'll see the updates and can get to work.

After I make my changes, I'm ready to preserve them. I run `git add .` and `git
commit -m "my commit message here"`. Then I can push that branch, or merge into
`master` and then push `master`.

There are also ways to give you more ownership over your remote repo, so that
you approve any changes I push before they affect the remote repo. In that case
I would make a `pull request` but I don't know all the details.


# Git<a id="orgheadline17"></a>

To understand all this, we have to keep in mind there is no "the file" anymore,
we are in a parallel universe and there are lots of versions of the same file.

We want to view several versions, and switch between universes at will.

## git &#x2013;help, git help <command> or <concept><a id="orgheadline1"></a>

First things first, git can help us out!

Hit q to get out of any of the git status pages. Otherwise you are stuck there,
which is frustrating.

## git branch<a id="orgheadline2"></a>

See local branches

## git branch -a<a id="orgheadline3"></a>

See local and remote branches.

## git checkout<a id="orgheadline4"></a>

If the branch already exists, `git checkout <branch>` will switch to it.

If it doesn't exist, `git checkout -b <new branch name>` will create it and switch
to it.

I think one is actually supposed to make new branches anytime one starts a new
change. You add and commit as you go. Then after you know it works, you merge
with your master branch. And then you push your master to the remote.

## git diff <source-branch> <target-branch><a id="orgheadline5"></a>

## git log<a id="orgheadline6"></a>

Shows commit history for the branch you just got.

## git fetch<a id="orgheadline7"></a>

git fetch is just fetch. it gets the remote branch, and leaves you on your own
branch.

Because it doesn't do anything extra, 

## git clone<a id="orgheadline8"></a>

git clone will get the entire repo. It also creates a remote called 'origin' so
you can push to it, sets up a local branch, and creates remote-tracking branches
for all the branches in the repo.

## git pull<a id="orgheadline9"></a>

git pull runs fetch and merge (or rebase).  

## git rebase<a id="orgheadline10"></a>

This command rewrites history. It takes history from one branch, makes all those
changes one by one to another branch, and then shows each of those changes as
part of the history of that branch.

Clearly it is one way to incorporate someone else's changes.

## git push<a id="orgheadline11"></a>

We're told to use this command like `git push origin master`. We have the command,
then the remote repo name "origin", then the name of the branch want to push.

If we change to a different branch, and then give the command that branch name,
that branch get pushed. Therefore, you can make a couple of different branches,
try out changes, and only push the ones you like.

## git checkout<a id="orgheadline12"></a>

This is how you switch to a different branch.

## git blame <path-to-file><a id="orgheadline13"></a>

Shows you the author of the commits!

## tracking and remote tracking branches<a id="orgheadline14"></a>

You have a local branch. And there is a remote branch. If you have just pulled
from the remote branch, the two look the same.

However, git does not want to get confused. It needs to remember that the remote
master it just got will soon look different from the master you are now working
on.

Under the hood, when you pull, git makes an `origin/master` version, and a `master`
version, and lets you work on the `master` version. git doesn't tell you this, it
just says you are working on `master`.

If you push to the remote master, then your `master`, the under-the-hood
`origin/master`, and the actual ="remote master"= all look the same.

If someone else has pushed to the remote master, and you try to push, then your
local `origin/master` gets updated when you try to push and then says you must
first `merge` the changes in the remote `master` to your working `master`. That way
the remote `master` doesn't get overwritten.

*Technically*, you can't change `origin/master`, it is just reflecting the
last-known status of the remote `master`.

## Resources<a id="orgheadline15"></a>

[Aha! git moments](<https://betterexplained.com/articles/aha-moments-when-learning-git/>)  
[Heavy going, but explains the difference between tracking branches and remote-tracking branches](http://www.gitguys.com/topics/tracking-branches-and-remote-tracking-branches/)  
[Never work on master, never commit to the master branch](http://www.markjberger.com/git-tips-for-beginners/)  
[Be promiscuous: Git means never having to say "you should have"](http://2ndscale.com/rtomayko/2008/the-thing-about-git)
[The git parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html)  

<https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches>


[Think like (a) Git](http://think-like-a-git.net/)
[Mary Rose Cook: Git in Six Hundred Words](https://maryrosecook.com/blog/post/git-in-six-hundred-words)

## Simple workflow<a id="orgheadline16"></a>

I clone the repo.

Then I make a new branch with checkout.

I work on the branch.
I push it.

Next, you have to merge the changes, or it's my turn after you've pushed some changes.

git fetch

Then git diff.
If all the changes are good, git merge.

And that's it. Now we are up to date.