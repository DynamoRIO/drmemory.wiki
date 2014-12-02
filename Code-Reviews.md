# Code review policies

# Code Reviews

A code review is required for any change to the trunk of the svn repository
or a branch that is not private to a single developer.  This is regardless
of how seemingly trivial the change is!  ***All changes must be reviewed!***

## Review Mechanism

We use Rietveld for online code reviews.  Make sure you have added any new files locally to version control prior to generating a diff using one of the methods below, as both of them use your version control system to create the diff for review.

Also make sure you have built and tested your change using the [pre-commit test suite](TestSuite#Pre-Commit_Test_Suite).

### Code reviews using upload.py directly

First, obtain [upload.py](http://codereview.appspot.com/static/upload.py).  You can use the copy in dynamorio/make/upload.py. Note that this upload.py will not work with python 3 as of now. You will get syntax errors.

Then execute upload.py to create an issue.  Initially you will want to manually finalize the issue by examining and editing the code review page created by upload.py.   Once the issue description and patchset contents are how you want them to appear, publish the review ("Publish+Mail Comments") in order to send email asking for a review.

Be sure to CC the drmemory-devs googlegroups mailing list on every review.  If you are not already a member of that group you may want to request membership.

You can fully automate publishing of reviews through arguments to upload.py.  Here is a sample bash function for automating code reviews (replace "*at*" appropriately):

```
# sample usage: drmemreview john.doe@gmail.com "i#123456: fix Windows 98 leak checking"
# arg 1: reviewer email
# arg 2: title of review (usually prefixed by issue tracker #)
# arg 3 (optional): passed straight to "git diff" for a custom diff
# arg 4 (optional): additional args to upload.py (e.g., "-i nnnnn" to update an existing review #nnnnn)
function drmemreview {
    echo "Reviewer: $1" > /tmp/diffnotes
    echo $2 >> /tmp/diffnotes
    git log ${3:-origin/master..} | sed '/^commit/d;/^Author/d;/^Date/d;s/^    //;' >> /tmp/diffnotes
    /my/drmemory/checkout/dynamorio/make/upload.py -y -r $1 $4 -t "$2" -F /tmp/diffnotes --send_mail --cc=drmemory-devs_at_googlegroups.com ${3:-origin/master..}
}
```

On Rietveld, iterate until you receive a "LGTM" ("Looks Good To Me") comment.  You can re-run upload.py with the -i nnn argment to add a new patchset to an existing review (for the above function, pass that as the 4th argument).

### Code reviews using `git cl`

If you are using `git-svn` (see UsingGit), you can use the `git cl` tool, which provides several benefits:

 1. It keeps track of the code review issue number, making it easier to add a new patch to an existing review.
 1. It automatically adds a link to the code review in the final subversion commit message.

First, obtain `git-cl`:

```
cd <somedir>
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```

Now add `<somedir>/depot_tools` to your path so that `git-cl` is on the path.

Next, perform a one-time configuration inside your git checkout (replacing "*at*" with "@") by running `git cl config`.  Just press enter for all but the CC list and the ViewVC URL, as follows:

```
% git cl config
Rietveld server (host[[https://codereview.appspot.com](:port])):
CC list:drmemory-devs_at_googlegroups.com
Private flag (rietveld only):
Tree status URL:
ViewVC URL:http://code.google.com/p/drmemory/source/detail?r=
Bug Prefix:
```

Now you can create a new code review by running `git cl upload` in the git branch where your code change is locally committed.  The `git-cl` tool supports only one changelist for review per branch, so use a separate branch for each code change you'd like reviewed.

The `git cl upload` command will prompt you for the code review description.  In addition to adding a summary of the code changes, use the "BUG=" and "R=" fields to specify the issue tracker number and the reviewer.  For example:

```
When setting a menu item, MENUITEMINFOW.dwTypeData's string must be
walked (null-terminated) to find the size, as MENUITEMINFOW.cch is
ignored.

BUG=1463
R=reviewer@email.address
```

Now navigate to the review page and publish it ("Publish+Mail Comments") in order to send email asking for a review.  You can alternatively run `git cl upload --send-mail` to publish the review automatically.

To add a new patchset to the review, simply commit it locally and run `git cl upload` again.  Publish the new patchset with a comment like "PTAL" ("Please Take A Look") to notify the reviewer that a new patchset is available for review.

Once you've iterated until a "LGTM" is received from the reviewer, commit using `git cl dcommit` (instead of `git svn dcommit`) in order to attach the review URL and to clear the changelist state from the git branch.
