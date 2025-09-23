# Test First Release Candidate of Merged KPNO-LBL Branches

The merged branches will have the version string "PETAL_v2.10". This first release candidate (RC1) has the following minimal changes:
 - normalize white space and line endings
 - resolve 20 merge conflicts documented [[here|LBL_KPNO_diffs]].

The github release associated with RC1 is [here](https://github.com/dkirkby/plate-control-dev/releases/tag/PETAL_v2.10rc1).

## RC1 Installation Instructions

Login to NERSC where there is an SVN mirror of the DESI online code. Navigate to a working directory.

Download the [RC1 archive](https://github.com/dkirkby/plate-control-dev/archive/refs/tags/PETAL_v2.10rc1.tar.gz) from github to your working directory, e.g. using:
```
curl -L -o PETAL_v2.10rc1.tar.gz https://github.com/dkirkby/plate-control-dev/archive/refs/tags/PETAL_v2.10rc1.tar.gz
```

Checkout the SVN branch used at LBL before the merge (revision 144734):
```
svn co -r 144734 https://desi.lbl.gov/svn/code/focalplane/plate_control/branches/lbl plate_control_lbl
```

Unpack the archive into the SVN checkout, overwriting all files:
```
cd plate_control_lbl
tar --strip-components=1 zxf ../PETAL_v2.10rc1.tar.gz
```


