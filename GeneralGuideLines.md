# General Guidelines

## Submitting Patches

> This section applies only when working with the source tarball, see [Git Best Practices](#git-best-practices) when working with a clones git repository

So, you've identified a simple problem, and you're about to post a message to the mailing list to let us know … well hold on there, buckaroo! Have you considered just submitting a patch?

1. If you have the skills to identify what broke, you have the skills to write a patch.
2. A patch is a concise description of your proposed change; in fact, it may take less effort to create a patch than to describe the problem in e-mail - "a patch is worth a thousand words".
3. Reduces the workload for other developers. Your patch may be trivial, but it's more efficient when you create it - another developer has to take time to understand your description of the problem, formulate a fix, build, and test it - this time adds-up quickly.
4. Your issue may be platform, distribution, or machine-specific. Give developers *some* credit - most have a preferred platform where they do the majority of their work - if they haven't already identified and addressed your problem, it's quite likely that they've never seen it. Asking that person to make platform-specific changes on your behalf is counterproductive, since they have no way of testing those changes and are "flying blind".
5. It'll make you feel good.

### Creating a patch from a tarball

If you obtained the source from a tarball, or you only need to patch a single file, manually running diff is sufficient:

* From the top-level directory in the tarball source tree:
* Make a copy of the original, unmodified file:

``` bash
 $ cp path/to/file/foo.cpp path/to/file/foo.cpp.old
```

* Edit the original `foo.cpp` file to fix the problem, compile, and test.
* To create your patch, use the GNU diff command, redirecting its output to a file:

``` bash
$ diff -u path/to/file/foo.cpp.old path/to/file/foo.cpp > my_changes.patch 
```

* `my_changes.patch` will contain the differences between the original and modified files. Send it to the mailing list with a brief explanation, or submit it to the patches section of the website.

### Applying a patch

Now that you're creating and submitting patches like a pro, you may find yourself wanting to apply someone else's patch to your source tree:

* Download the patch and save it to the top-level directory in your source tree.
* Use the GNU patch command to apply the patch:

``` bash
$ patch -p0 < your_changes.patch 
```

* For a thorough introduction to diffs and patching, use the GNU info manual to learn about the diff and patch commands:

``` bash
$ info Diff 
```

> ... note that that's "Diff" and not "diff".

Now get on out there and contribute!

## Git Best Practices

### Identification

This guide covers only the specifics of contributing to Aqsis using git, it does not go into any detail about general git usage, for this information see the git documentation.

Firstly, make sure you are identified with git, this information will be used when submitting updates, and is irrevocably fixed into the git repo, so make sure it's right. You can apply these changes globally for all git repos you work on, or locally to the aqsis git repo. The main identification options are…

``` bash
$ git config [--global] user.name "Your Name"
$ git config [--global] user.email "your.name@your.host.com"
```

### Commit Messages

Various git tools use the first line of a commit message when displaying information. Therefore, it is generally good practice to provide a short summary in the first line, and then followup with more detail in the remainder of the message.

```
This change fixes bug #nnn.

The problem highlighted in the bug report involved making the 
following changes...

 - Rename a file.
 - Change the way something works.
 - etc.
```

Git maintains the structure of the message, so it's possible to use spacing to your advantage, and include things like the bullet markers in the above example for clarity.

### Submitting Changes

The distributed nature of git allows us to control more closely the application of changes to the main repository that we could with Subversion. The approach we've currently adopted is to channel all contributions through one of a small number of _gatekeepers_ who have write access to the main repository. The gatekeepers are organised by their specialisation, and the list is fluid, as such the best approach is to ask on the developer mailing list, or IRC channel for details of who is the most appropriate gatekeeper to send your changes to.

The changes themselves can be provided by either supplying the gatekeeper with a public URL and branch name for your repository, or creating a patch using the following commands and sending it by email.

``` bash
$ git checkout <your branch>
$ git rebase origin/master
$ git format-patch --stdout origin/master > <patchfile name>
```

## Code Reviews

When submitting changes, it is often valuable to request a review from more experienced developers. SourceForge provides the `CodeStriker` application for this purpose. CodeStriker doesn't directly work with git as of this writing, but can work perfectly well with git generated patches.

* Generate a patch containing your changes, as described above.
* Login to [CodeStriker](http://apps.sourceforge.net/codestriker/aqsis) and fill in the details of your change.
  * Fill in at least a title and description for the topic.
  * The tags, module, default to HEAD and repository fields are not currently used.
  * Select a suitable project from the dropdown list, use trunk if you're not sure which project your change belongs to.
* Upload the patch file using the topic text upload field.
* If possible, add the name of at least one experienced developer, use the developer mailing list and IRC to determine who best to include.
* Create the topic.

If you have included a developer name in the topic, that developer will review the code as soon as possible, if not, post a mail to the developer mailing list pointing at your code review topic, and asking if someone can review the code. A developer will pick up the topic.

During the review, developers will add comments to the topic and you will receive a notification email for each one. Where appropriate make the necessary changes, and respond. When the review process is complete, you can continue with the submission process described above, and close the topic.

## Bug Report Cycle

The following flow diagram describes the flow of status for a bug report. The greyed boxes indicate a change of status of the bug, this status consists of a number of elements in the SF bug report page, including **Assigned To:**, **Status:**, **Priority:** and **Resolution:**.

The information contained here applies to the bug flow as related to the developer, it is important that any developers working on fixing bugs properly follow this guide. It not only allows the proper tracking of who is working on what, and thus avoids duplicated effort, but ensures that reporters are kept informed about bug status.

You will notice a number of _Comment_ boxes, these are the minimum number of places a developer should make append comments to the bug report, it is not only allowed, but actively encouraged for a developer to comment as much as possible during the life of a bug. This ensures that any interested parties can remain aware of the status of a bug, and be assured that work is being done to resolve it.

> The final step; to add a test to the regression suite; is not optional. It is imperative that this step is completed in order to ensure the ongoing reliability of Aqsis. This step usually involves taking the sample from the bug report and wrapping it into a test structure. The process for adding a test to the suite is detailed Here.

![bugreporting](http://lab.aqsis.co/_media/dev/ditaa_bugreporting_9da65017accf41cb759374599b826e50.png?cache=)
