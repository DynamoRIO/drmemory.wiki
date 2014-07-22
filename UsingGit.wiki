#summary Tips for using git-svn with Dr. Memory

= Git-Svn =

While the Dr. Memory repository is subversion, we recommend using git locally via git-svn.

Check out with a command like this:

{{{
git svn clone --username <username> https://drmemory.googlecode.com/svn --stdlayout src
}}}

= DynamoRIO =

We recommend also using git-svn for DynamoRIO:

{{{
git svn clone --username <username> https://dynamorio.googlecode.com/svn --stdlayout src
}}}

And then linking the two together by adding a symbolic link inside the Dr. Memory checkout that points at the DynamoRIO checkout.  On Windows, use a junction (CMake is not able to follow a directory symbolic link).

To make the junction, run this as admin from the Dr. Memory source directory:

{{{
mklink /J dynamorio 'c:\path\to\dynamorio\git-svn\src'
}}}

You can enable non-admin privileges to create junctions by running secpol.msc and adding yourself to:

{{{
Security Settings | Local Policies | User Rights Assignment | Create symbolic links
}}}

You'll need to manually update the separate DynamoRIO checkout, however, whenever the svn:externals revision is bumped.

Do not use the linked or embedded DynamoRIO checkout for development!  Treat it as a read-only copy and only update it when the svn:externals is also updated.  Use a separate DynamoRIO checkout for active development.

= !GoogleTest =

Dr. Memory contains another svn:externals embedded checkout for !GoogleTest, in third_party/googletest/.  When using git-svn, this directory needs to be a symbolic link to or a copy of the corresponding directory of a subversion checkout.  See the DynamoRIO section above for how to make symbolic links as junctions on Windows.