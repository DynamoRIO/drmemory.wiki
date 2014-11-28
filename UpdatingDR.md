#summary Instructions for updating the DynamoRIO version embedded inside DrMem

= DynamoRIO Inside Dr. Memory =

DynamoRIO is included inside the Dr. Memory source tree as an svn:externals property on trunk.  We support both building that embedded DR along with pointing to an already-built separate DR export tree.  For an externally-build DR with a separately-checked-out source tree when using git-svn, we typically use a symbolic link or junction (see UsingGit).

== Updating the DynamoRIO Version ==

You need to do this from a subversion checkout, not git-svn.

From top-level:

{{{
svn propget svn:externals trunk > /tmp/drver
}}}

Now manually (or otherwise) update the revision in the file.  Make sure there's still a newline after the line of text.

Then update the revision locally:

{{{
svn propset svn:externals -F /tmp/drver trunk
svn update
}}}

If Dr. Memory's sources are being changed to require this new version of DR, apply the Dr. Memory changes such that they will be included in the same commit that updates the svn:externals version.  Also add to the commit message something like "Relies on DR r2437.  Updates DR to r2437.".

If Dr. Memory won't build, or shouldn't be built, with any older version of DR, also update the set of the "DynamoRIO_VERSION_REQUIRED" variable in trunk/CMakeLists.txt.

Now run the Dr. Memory test suite *with an embedded DR, not with an already-built DR* to ensure it's happy with the updated DR.

Finally:

{{{
svn commit
}}}

In the log message state to which version you're updating DR, and why (typically to pull in a certain bug fix or new feature).