# SVN to GIT Migration

## Setup
Login in to NERSC where svn is installed and the online DESI svn repo is mirrored at https://desi.lbl.gov/svn/code (and browsable [here](https://desi.lbl.gov/trac/browser/code/focalplane/plate_control)):
```
> svn --version
svn, version 1.14.1 (r1886195)
...
```
Define the SVN repo to migrate:
```
export SVN_REPO="https://desi.lbl.gov/svn/code/focalplane/plate_control"
```
Check that no authentication is needed for access and get current status:
```
> svn info $SVN_REPO
Path: plate_control
URL: https://desi.lbl.gov/svn/code/focalplane/plate_control
Relative URL: ^/focalplane/plate_control
Repository Root: https://desi.lbl.gov/svn/code
Repository UUID: 10003831-d790-44f6-a3bc-8e9ec13a4ac3
Revision: 144734
Node Kind: directory
Last Changed Author: carldobson
Last Changed Rev: 144695
Last Changed Date: 2025-09-02 10:33:26 -0700 (Tue, 02 Sep 2025)
```
Install the SubGit command from [here](https://subgit.com/download) and unzip. Alias the subgit command:
```
alias subgit=$PWD/subgit-3.3.18/bin/subgit
```
and verify that it is installed correctly:
```
> subgit --version
SubGit version 3.3.18 ('Bobique') build #4495
  (c) TMate Software 2012-2024 (http://subgit.com/)
```
## Configuration
Designate where the configuration and bare git repo will go (dir will be created by next step):
```
export SUBGIT_OUT=$PWD/plate-control-subgit
```
Create a default configuration for the migration using:
```
subgit configure $SVN_REPO $SUBGIT_OUT
```
### Author Mapping
Get a list of all SVN commit authors using:
```
svn log --xml https://desi.lbl.gov/svn/code/focalplane/plate_control \
| awk -F'[<>]' '/<author>/{print $3}' \
| sort -u
```
This finds the following:
```
baweaver
brandonfreud
buckley
carldobson
dkirkby
duanyutong
elliotta
igershko
jguy
jhsilber
kevinfanning
klaush
kremin
parkerf
phoerler
schubnel
suksien
tmclaybaugh
zhangkai
```
Append lines to `$SUBGIT_OUT/subgit/authors.txt` to map these SVN usernames to GitHub usernames and emails when these are known. It is not necessary to map all authors. In this case, the mapping is:
```
baweaver = weaverba137 <benjamin.weaver@noirlab.edu>
buckley = buckleygeer <buckley@fnal.gov>
carldobson = carldobson-lbl <cadobson@lbl.gov>
dkirkby = dkirkby <dkirkby@uci.edu>
jguy = julienguy <jguy@lbl.gov>
jhsilber = joesilber <jhsilber@lbl.gov>
kevinfanning = kfanning <fanning@SLAC.Stanford.EDU>
klaush = daqiii <honscheid.1@osu.edu>
kremin = akremin <akremin@lbl.gov>
parkerf = parfa30 <parker.fagrelius@noirlab.edu>
schubnel = schubnel <schubnel@umich.edu>
```
### Import Options
Edit `$SUBGIT_OUT/subgit/config` to add the following option under the `[svn]` section:
```
[svn]
	...
	excludePath = *.zip
	...
```
The `excludePath` line excludes a 600Mb zip file `petalbox_img/petalcontroller1_0.zip` that was committed then deleted, and is not needed. There is also an `excludeBranches` option, but excluding no-longer active branches prevents the full commit history from being migrated.
## Migration
Use the following command to build a [bare git repo](https://www.geeksforgeeks.org/git/bare-repositories-in-git/) from the svn source, which takes about 25 mins:
```
subgit import $SUBGIT_OUT
```
The output is:
```
SubGit version 3.3.18 ('Bobique') build #4495

Translating Subversion revisions to Git commits...

    Subversion revisions translated: 144734.
    Total time: 1539 seconds.

IMPORT SUCCESSFUL
```
The bare git repo is now in $SUBGIT_OUT, which you can confirm with e.g.
```
git -C $SUBGIT_OUT rev-parse --is-bare-repository
```
## Verification
Check for the expected branches:
```
git -C $SUBGIT_OUT --no-pager branch
```
which should return:
```
  b141
  debian
  kpnolin
  kpnolinphi
  kpnolinphinc
  kpnolinphinc-a
  kpnopetalv2
  lbl
  lbldev
* master
  production
```
Create a zip file for the 2 active branches (files will be under $SUBGIT_OUT):
```
git -C $SUBGIT_OUT archive --format=zip --prefix=repo-lbl/ -o repo-lbl.zip lbl
git -C $SUBGIT_OUT archive --format=zip --prefix=repo-kpno/ -o repo-kpno.zip kpnopetalv2
```
Unzip these files:
```
unzip $SUBGIT_OUT/repo-lbl
unzip $SUBGIT_OUT/repo-kpno
```
Create clean svn checkouts of these branches for comparison:
```
svn co "$SVN_REPO/branches/lbl" svn-lbl
svn co "$SVN_REPO/branches/kpnopetalv2" svn-kpno
```
Verify that contents match:
```
diff -rq -- repo-lbl svn-lbl
diff -rq -- repo-kpno svn-kpno
```
The only (expected) differences should be:
```
Only in repo-lbl: .gitattributes
Only in svn-lbl: .svn
```
## Export to GitHub
Create a new public repo with no initial readme, license, gitignore, etc. The URL is https://github.com/dkirkby/plate-control-dev

Export the bare git repo (with all branches and tags) to GitHub using:
```
git -C $SUBGIT_OUT remote add github https://github.com/dkirkby/plate-control-dev.git
git -C $SUBGIT_OUT push --mirror github
```
Create the first page on the [plate-control-dev wiki](https://github.com/dkirkby/plate-control-dev/wiki) then copy this document into a new page titled Migration so that it is available [here](https://github.com/dkirkby/plate-control-dev/wiki/Migration).