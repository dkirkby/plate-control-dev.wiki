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
tar --strip-components=1 -zxf ../PETAL_v2.10rc1.tar.gz
```

## RC1 SVN Diffs

Generate diffs ignoring whitespace and save to a file:
```
svn diff --diff-cmd diff -x "-uBw" > LBL_KPNO_svn_diffs.txt
```

Here are the results:
```diff
Index: pecs/fp_setup.py
===================================================================
--- pecs/fp_setup.py    (revision 144734)
+++ pecs/fp_setup.py    (working copy)
@@ -44,7 +44,7 @@
 log_name = 'FP_setup_' + log_timestamp + '.log'
 log_path = os.path.join(log_dir, log_name)
 logger, logger_fh, logger_sh = simple_logger.start_logger(log_path)
-logger_fh.setLevel(logging.DEBUG)
+logger_fh.setLevel(logging.INFO)
 logger_sh.setLevel(logging.INFO)
 logger.info('FP_SETUP: script is starting. The logging is rather verbose, but please try to follow along. A summary of important notes are provided at t
he end.')
 simple_logger.input2(f'Alert: you are about to run the focalplane setup script to recover positioners or prepare the focalplane. This takes *up to half 
an hour* to execute. Hit enter to continue. ')
@@ -54,8 +54,6 @@
 logger.info(f'FP_SETUP: starting as exposure id {cs.exp.id}')
 
 cs.fvc_feedback_timeout = 120.0 #2 minutes everyday
-# if datetime.today().weekday() == 6: #this is sunday
-#     cs.fvc_feedback_timeout = 120.0 #2 minutes!
 
 #from 1p_calib import onepoint # doesn't work
 import importlib
```
```diff
Index: pecs/get_calibrations.py
===================================================================
--- pecs/get_calibrations.py    (revision 144734)
+++ pecs/get_calibrations.py    (working copy)
@@ -6,6 +6,7 @@
 
 import argparse
 parser = argparse.ArgumentParser(description=__doc__)
+parser.add_argument("-i", "--instance",type=str, help = 'Instance name (desi_<obsday> is default>')
 parser.add_argument('-ptl', '--petal_ids', type=str, default='kpno', help='Comma-separated integers, specifying one or more PETAL_ID number(s) for which
 to retrieve data. Defaults to all known petals at kpno. Alternately argue "lbnl" for all known petals at lbnl.')
 parser.add_argument('-o', '--outdir', type=str, default='.', help='Path to directory where to save output file. Defaults to current dir.')
 parser.add_argument('-m', '--comment', type=str, default='', help='Comment string which will be included in output file metadata.')
@@ -42,6 +43,11 @@
 logger, _, _ = simple_logger.start_logger(log_path)
 assert2 = simple_logger.assert2
 
+# determine instance name to join
+inst = uargs.instance
+if not isinstance(inst, str):
+    inst = f'desi_{obs_day()}'
+
 # validate petal ids
 default_petal_ids = {'kpno': {2, 3, 4, 5, 6, 7, 8, 9, 10, 11},
                      'lbnl': {0, 1}}
@@ -200,6 +206,12 @@
     # First check for Pyro Name Server
     import Pyro4
     try:
+        logger.info(f'Joining instance {inst}')
+        join_instance(inst, must_be_running=True)
+    except Exception as e:
+        logger.error(f'Failed to join instance {inst}: {str(e)}')
+        sys.exit(1)
+    try:
         Pyro4.locateNS()
         logger.info('found name server')
     except Pyro4.errors.NamingError:
```
```diff
Index: pecs/pecs.py
===================================================================
--- pecs/pecs.py        (revision 144734)
+++ pecs/pecs.py        (working copy)
@@ -61,7 +61,7 @@
         self.logger = logger
         self.input = inputfunc
 
-        self.fvc_feedback_timeout = 60.0
+        self.fvc_feedback_timeout = 120.0
         self.execute_move_timeout = 120.0
 
         pecs_local = ConfigObj(PECS_CONFIG_FILE, unrepr=True, encoding='utf-8')
```
```diff
Index: pecs/set_calibrations.py
===================================================================
--- pecs/set_calibrations.py    (revision 144734)
+++ pecs/set_calibrations.py    (working copy)
@@ -22,7 +22,7 @@
                 'NUM_OUTLIERS_EXCLUDED_STATIC', 'NUM_OUTLIERS_EXCLUDED_DYNAMIC'}
 commit_prefix = 'COMMIT_'
 commit_keys = {key: commit_prefix + key for key in valid_keys}
-boolean_keys = set(commit_keys.values()) | {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED',}
+boolean_keys = set(commit_keys.values()) | {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED','ZENO_MOTOR_P','ZENO_MOTOR_T',}
 float_keys = (valid_keys | fit_err_keys) - boolean_keys
 no_nominal_val = {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED', 'POS_P', 'POS_T',
                   'KEEPOUT_EXPANSION_THETA_RADIAL', 'KEEPOUT_EXPANSION_PHI_RADIAL',
```
```diff
Index: petal/petal.py
===================================================================
--- petal/petal.py      (revision 144734)
+++ petal/petal.py      (working copy)
@@ -263,12 +263,13 @@
 
         self.petal_debug = {'linphi_verbose': 1,            # Set 'linphi_verbose' to 2 for more verbose linphi related output
                             'cancel_anneal_verbose': True } # Set 'cancel_anneal_verbose'to False if no messages about canceling annealing are desired
+                                                            # Set 'compact_linphi' to True to compact move tables before conversion for LinPhi operation
 
     def petal_version(self):
         """
         Returns string PETAL version id
         """
-        version = 'PETAL_kpnolinphinc-a_v2.09'  # MUST be changed manually!
+        version = 'PETAL_v2.10'  # MUST be changed manually!
         if self.simulator_on:
             return version+'-Sim'
         else:
```
```diff
Index: petal/posmovetable.py
===================================================================
--- petal/posmovetable.py       (revision 144734)
+++ petal/posmovetable.py       (working copy)
@@ -310,6 +310,18 @@
             return None
         return self.rows[rowidx].data[dist_label[axisid]]
 
+    def get_prepause(self, rowidx):
+        ''' Returns prepause (integer msec) for specified axis in row of move table '''
+        if rowidx >= len(self.rows):
+            return None
+        return self.rows[rowidx].data['prepause']
+
+    def get_postpause(self, rowidx):
+        ''' Returns postpause (integer msec) for specified axis in row of move table '''
+        if rowidx >= len(self.rows):
+            return None
+        return self.rows[rowidx].data['postpause']
+
     # setters
     def set_move(self, rowidx, axisid, distance):
         """Put or update a move distance into the table.
@@ -396,6 +408,26 @@
             if not has_motion and not has_prepause and not has_postpause:
                 del self.rows[i]
 
+    def compact(self):
+        '''Removes two things from table:
+
+            1. Any "zero" rows, i.e. with no motion and no pauses.
+            2. Any pause-only rows (except the first)
+
+        Compacting is performed only on the user-defined rows, *not* on any
+        internally auto-generated _rows_extra.
+        '''
+        for i in reversed(range(len(self.rows))):
+            if i != 0:
+                if not self.rows[i].has_motion:
+                    prepause = self.get_prepause(i)
+                    postpause = self.get_postpause(i)
+                    if prepause or postpause:
+                        prev_postpause = self.get_postpause(i-1)
+                        prev_postpause += prepause + postpause
+                        self.set_postpause(i-1, prev_postpause)
+                    del self.rows[i]
+
     # row manipulations
     def insert_new_row(self, index):
         newrow = PosMoveRow()
```
```diff
Index: petal/posschedulestage.py
===================================================================
--- petal/posschedulestage.py   (revision 144734)
+++ petal/posschedulestage.py   (working copy)
@@ -101,6 +101,9 @@
 #       last_motor_direction is always > 0
 #       last_motor_direction = table.posmodel.linphi_params['LAST_P_DIR']
         last_motor_direction = 1
+        vrbose = self.petal_debug.get('linphi_verbose')
+        if self.petal_debug.get('compact_linphi'):
+            table.compact()
         if table.has_phi_motion:
             new_table = table.copy()
             idx = 0
@@ -110,6 +113,7 @@
             for row in table.rows:
                 phi_dist = table.get_move(idx, pc.P)
                 theta_dist = table.get_move(idx, pc.T)
+                postpause = table.get_postpause(idx)
                 if phi_dist == 0:
                     if verbose:
                         self.printfunc(f'no phi movement in old row {idx}, new row {l_idx}, skipping') # DEBUG
@@ -143,9 +147,12 @@
                         self.printfunc(f'original index = {idx}, new indices = {l_idx}, {l_idx+1}') # DEBUG
                     new_table.set_move(l_idx, pc.P, first_move)
                     new_table.set_move(l_idx, pc.T, 0.0)
+                    new_table.set_postpause(l_idx, 0)
                     new_table.insert_new_row(l_idx + 1)
                     new_table.set_move(l_idx + 1, pc.P, second_move)
                     new_table.set_move(l_idx + 1, pc.T, theta_dist)
+                    if postpause:
+                        new_table.set_postpause(l_idx + 1, postpause)
 # Second move is always >0, so LAST_P_DIR is always 1, never -1
 #                   table.posmodel.linphi_params['LAST_P_DIR'] = 1 if second_move > 0 else -1  # store new direction
                     idx += 1
```
```diff
Index: ups/plate_control.table
===================================================================
--- ups/plate_control.table     (revision 144734)
+++ ups/plate_control.table     (working copy)
@@ -4,6 +4,9 @@
 #setupOptional(PositionerIndexTable --keep)
 setupOptional(PosMoveDB)
 envSet(PETAL_PATH, ${PRODUCT_DIR}/petal)
+#envSet(PECS_CONFIG_FILE, '/data/focalplane/fp_settings/hwsetups/pecs_kpno.cfg')
+#envSet(FOCALPLANE_HOME, '/data/focalplane/')
+addAlias(fp_setup, ${PRODUCT_DIR}/pecs/fp_setup.py)
 pathPrepend(PATH, ${PRODUCT_DIR}/bin)
 pathPrepend(PYTHONPATH, ${PRODUCT_DIR}/petal)
 pathPrepend(PYTHONPATH, ${PRODUCT_DIR}/pecs)
```
