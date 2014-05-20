This page is used as a starting point for contributing to the development of `gazebo_yarp_plugins`.

## Code style
We try to adopt a consistent code style.
If you want to contribute to this project we kindly ask you to conform to the code style guidelines in order to have a more beautiful and uniform code.

We do not enforce the style (at least at the current stage) but in the future we will probably offer scripts to ease the process.
Because of the above point we are also not so meticulous in complaining about wrong style.

At last: the style we adopt. We try to use the Webkit coding style (see [WebKit page](http://www.webkit.org/coding/coding-style.html)).

## Patches and feature contribution
The contribution follows the classical GitHub stages:
* open an issue (so we can discuss the problem and possible solutions)
* develop the changes
* fork the project and submit the pull-request

## Repository structure and releases management.
This part is mainly targeted to ''internal'' members.
The repository has two (2) permanent branches:
* master
* development

The `master` branch contains the stable code. Release versions will be tagged only in this branch.
The `development` branch contains unstable (but hopefully compilable) code.
Every feature with can take some effort (i.e., more than one commit) to be developed will be implemented in a separate branch (e.g. `feature/feature_name`). When its development is concluded it will be merged into `development` and the temporary branch will be deleted.
Rapid fixes can be made directly into `development` or `master` (but just remember to propagate the changes to the right places). For more complex issues, again, a new branch must be created (e.g. `fix/fix_name`).
When we want to freeze (i.e., no more features, just code cleaning and error fixing) we will create fork the `development` branch into a new branch named `release/release_version`. No new features are allowed in this branch. 
When the code will be stable the branch will be merged into both `development` and `master` (plus a tag on `master`).



