# Diffs between the lbl and kpnopetalv2 branches

Based on the current versions of plate-control run at LBL and KPNO as of 15-Sep-2025. In the diff excerpts below, the lbl branch is red and the kpnopetalv2 branch is green. The output below was produced using:
```
git diff lbl..kpnopetalv2
```

### pecs/fp_setup.py

#### 1.1

Keep red lines

```diff
@@ -14,16 +14,11 @@ from DOSlib.util import obs_day
 from DOSlib.join_instance import join_instance
 from argparse import ArgumentParser
 
-default_num_tries = 2
-
 parser = ArgumentParser(description="FP_SETUP: nightly setup for the DESI focal plane.")
 parser.add_argument("-i", "--instance",type=str, help = 'Instance name (desi_<obsday> is default>')
-parser.add_argument("-n", "--num_tries",type=int, default=default_num_tries, help = f'Number of tries for disambiguate_theta, default is {str(default_num_tries)}')
 args = parser.parse_args()
 
 inst = args.instance
-num_tries = args.num_tries
-
 # reset Pyro variables
 os.environ['PYRO_NS_HOST'] = ''
 os.environ['PYRO_NS_PORT'] = ''
```
#### 1.2

use INFO log level

```diff
@@ -44,7 +39,8 @@ log_timestamp = pc.filename_timestamp_str()
 log_name = 'FP_setup_' + log_timestamp + '.log'
 log_path = os.path.join(log_dir, log_name)
 logger, logger_fh, logger_sh = simple_logger.start_logger(log_path)
-logger_fh.setLevel(logging.DEBUG)
+#logger_fh.setLevel(logging.DEBUG)
+logger_fh.setLevel(logging.INFO)
 logger_sh.setLevel(logging.INFO)
 logger.info('FP_SETUP: script is starting. The logging is rather verbose, but please try to follow along. A summary of important notes are provided at the end.')
 simple_logger.input2(f'Alert: you are about to run the focalplane setup script to recover positioners or prepare the focalplane. This takes *up to half an hour* to execute. Hit enter to continue. ')
```
#### 1.3

Use 120s timeout everyday

```diff
@@ -53,9 +49,8 @@ cs = PECS(interactive=False, test_name=f'FP_setup', logger=logger, inputfunc=sim
 cs.ptlm.record_script_usage(script='fp_setup', alarm_id=1801, message='FP_SETUP starting...')
 logger.info(f'FP_SETUP: starting as exposure id {cs.exp.id}')
 
-cs.fvc_feedback_timeout = 120.0 #2 minutes everyday
-# if datetime.today().weekday() == 6: #this is sunday
-#     cs.fvc_feedback_timeout = 120.0 #2 minutes!
+if datetime.today().weekday() == 6: #this is sunday
+    cs.fvc_feedback_timeout = 120.0 #2 minutes!
 
 #from 1p_calib import onepoint # doesn't work
 import importlib
```
#### 1.4

Use red line

```diff
@@ -153,7 +148,7 @@ try:
 
     logger.info('FP_SETUP: running disambiguation loops...')
     enabled_before_disambig = get_pos_set('enabled')
-    disambig_obj = disambig_class(pecs=cs, logger=logger, num_meas=1, check_unmatched=True, num_tries=num_tries)
+    disambig_obj = disambig_class(pecs=cs, logger=logger, num_meas=1, check_unmatched=True, num_tries=2)
     ambig = disambig_obj.disambig()
     logger.info('FP_SETUP: Disambiguation loops complete.')
     if ambig:
```
#### 1.5

Use red line (typo fix)

```diff
@@ -205,7 +200,7 @@ except (Exception, KeyboardInterrupt) as e:
     err = e
     logger.error('FP_SETUP crashed! See traceback below:')
     logger.critical(traceback.format_exc())
-    logger.info('Attempting to perform cleanup before hard crashing. Configure the instance before trying again.')
+    logger.info('Attempting to preform cleanup before hard crashing. Configure the instance before trying again.')
     try:
         logger.info('FP_SETUP: Re-disabling initially disabled positioners for safety...')
         ret = cs.ptlm.disable_positioners(ids=initial_disabled, comment='FP_SETUP - crashed in execution, resetting disabled devices')
```

### pecs/get_calibrations.py

#### 2.1

Keep green lines (?)

```diff
@@ -199,6 +199,15 @@ if online:
     import signal
     # First check for Pyro Name Server
     import Pyro4
+    # try to join instance
+    inst='desi_'+obs_day()
+    logger.info('Joining instance')
+    try:
+        join_instance(inst, must_be_running=True)
+        logger.info('Joined instance')
+    except Exception as e:
+        logger.info('Failed to join instance. %r' % str(e))
+        sys.exit()
     try:
         Pyro4.locateNS()
         logger.info('found name server')
```

### pecs/pecs.py

#### 3.1

Use 120s (green)

```diff
@@ -61,7 +61,7 @@ class PECS:
         self.logger = logger
         self.input = inputfunc
 
-        self.fvc_feedback_timeout = 60.0
+        self.fvc_feedback_timeout = 120.0
         self.execute_move_timeout = 120.0
 
         pecs_local = ConfigObj(PECS_CONFIG_FILE, unrepr=True, encoding='utf-8')
```
#### 3.2

Use red lines since they should be equiv to green lines at KPNO

```diff
@@ -589,8 +589,8 @@ class PECS:
             self.print(f'FVCCollector.collect returned code: {retcode}')
             if retcode == 'SUCCESS':
                 wait_time = 60 #wait for data transfer, maybe make this calculated time*iterations?
-                exit_cond = lambda : os.path.isfile(f'{destination}/{self.fvc_role.lower()}-{self.exp.id:08}.fits.fz')
-                self.print(f'Sleeping for maximum {wait_time} to wait for FVC data transfer of {destination}/{self.fvc_role.lower()}-{self.exp.id:08}.fits.fz...')
+                exit_cond = lambda : os.path.isfile(f'{destination}/fvc-{self.exp.id:08}.fits.fz')
+                self.print(f'Sleeping for maximum {wait_time} to wait for FVC data transfer...')
                 self.countdown_sec(wait_time, break_condition=exit_cond) #wait a minute for data transfer/break early if file exists
                 self.print('FVC data associated with exposure ID '
                            f'{self.exp.id} collected to: {destination}')
```

### pecs/set_calibrations.py

#### 4.1

Keep green line

```diff
@@ -22,7 +22,7 @@ fit_err_keys = {'FIT_ERROR_STATIC', 'FIT_ERROR_DYNAMIC', 'FIT_ERROR',
                 'NUM_OUTLIERS_EXCLUDED_STATIC', 'NUM_OUTLIERS_EXCLUDED_DYNAMIC'}
 commit_prefix = 'COMMIT_'
 commit_keys = {key: commit_prefix + key for key in valid_keys}
-boolean_keys = set(commit_keys.values()) | {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED',}
+boolean_keys = set(commit_keys.values()) | {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED','ZENO_MOTOR_P','ZENO_MOTOR_T',}
 float_keys = (valid_keys | fit_err_keys) - boolean_keys
 no_nominal_val = {'DEVICE_CLASSIFIED_NONFUNCTIONAL', 'CLASSIFIED_AS_RETRACTED', 'POS_P', 'POS_T',
                   'KEEPOUT_EXPANSION_THETA_RADIAL', 'KEEPOUT_EXPANSION_PHI_RADIAL',
```
#### 4.2

Keep red lines (?)

```diff
@@ -53,7 +53,6 @@ doc += f' intended to be saved to the online db. {format_info}'
 parser = argparse.ArgumentParser(description=doc)
 parser.add_argument('-i', '--infile', type=str, required=True, help='path to input csv file')
 parser.add_argument('-s', '--simulate', action='store_true', help='perform the script "offline" with no storing to memory or database')
-parser.add_argument('-t', '--talkative', action='store_true', help='be talkative')
 args = parser.parse_args()
 
 # read input data
```
#### 4.3

Keep red lines (?)

```diff
@@ -97,8 +96,6 @@ for key in float_keys & set(table.columns):
     table[key] = [float(x) if x not in truefalse else truefalse[x] for x in table[key]]
 
 # validate the table format
-if args.talkative:
-    logger.info(f'Columns: "{table.columns}"')
 assert2('POS_ID' in table.columns, 'No POS_ID column found in input table')
 for key in set(table.columns):  # set op provides a copy
     remapped_key = dbkey_for_key(key)
```
#### 4.4

Keep red lines (?)

```diff
@@ -108,8 +105,6 @@ for key in set(table.columns):  # set op provides a copy
         table.rename_column(key, dbkey_for_key(key))
         logger.warning(f'For compatibility with online DB, renamed column {key} to {remapped_key}')
 keys = valid_keys & set(table.columns)
-if args.talkative:
-    logger.info(f'keys: "{keys}"')
 assert2(len(keys) > 0, 'No valid parameter columns found in input table')
 no_commit_key = {key for key in keys if commit_keys[key] not in table.columns}
 assert2(len(no_commit_key) == 0, f'Input table params {no_commit_key} lack {commit_prefix}-prefixed fields. {format_info}')
```
#### 4.5

Keep red lines (only whitespace is different)

```diff
@@ -122,9 +117,9 @@ requested_posids = set()
 for key in keys:
     column = table[key]
     commit_key = commit_keys[key]
-    commit_type_ok = table[commit_key].dtype in [int, bool]     # [np.int, np.bool]
+    commit_type_ok = table[commit_key].dtype in [int, bool]  #[np.int, np.bool]
     assert2(commit_type_ok, f'{commit_key} data type must be boolean or integer representing boolean')
-    data_type_ok = column.dtype in [int, float, bool]    # [np.int, np.float, np.bool]
+    data_type_ok = column.dtype in [int, float, bool]     #[np.int, np.float, np.bool]
     assert2(data_type_ok, f'{key} data type must be numeric or boolean')
     commit_requested = table[commit_key]
     def assert_ok(is_valid_array, err_desc):
```

### petal/petal.py

#### 5.1

Let's start a new version naming scheme with a matching tag.

```diff
@@ -263,12 +263,13 @@ class Petal(object):
 
         self.petal_debug = {'linphi_verbose': 1,            # Set 'linphi_verbose' to 2 for more verbose linphi related output
                             'cancel_anneal_verbose': True } # Set 'cancel_anneal_verbose'to False if no messages about canceling annealing are desired
+                                                            # Set 'compact_linphi' to True to compact move tables before conversion for LinPhi operation
 
     def petal_version(self):
         """
         Returns string PETAL version id
         """
-        version = 'PETAL_kpnolinphinc-a_v2.09'  # MUST be changed manually!
+        version = 'PETAL_kpnopetalv2_v2.09'  # MUST be changed manually!
         if self.simulator_on:
             return version+'-Sim'
         else:
```

### petal/posmovetable.py

#### 6.1

Add green lines

```diff
@@ -310,6 +310,18 @@ class PosMoveTable(object):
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
```
#### 6.2

Add green lines

```diff
@@ -396,6 +408,26 @@ class PosMoveTable(object):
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

### petal/posschedulestage.py

#### 7.1

Add green lines (?)

```diff
@@ -101,6 +101,9 @@ class PosScheduleStage(object):
 #       last_motor_direction is always > 0
 #       last_motor_direction = table.posmodel.linphi_params['LAST_P_DIR']
         last_motor_direction = 1
+        vrbose = self.petal_debug.get('linphi_verbose')
+        if self.petal_debug.get('compact_linphi'):
+            table.compact()
         if table.has_phi_motion:
             new_table = table.copy()
             idx = 0
```
#### 7.2

Add green lines

```diff
@@ -110,6 +113,7 @@ class PosScheduleStage(object):
             for row in table.rows:
                 phi_dist = table.get_move(idx, pc.P)
                 theta_dist = table.get_move(idx, pc.T)
+                postpause = table.get_postpause(idx)
                 if phi_dist == 0:
                     if verbose:
                         self.printfunc(f'no phi movement in old row {idx}, new row {l_idx}, skipping') # DEBUG
```
#### 7.3

Add green lines

```diff
@@ -143,9 +147,12 @@ class PosScheduleStage(object):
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

### ups/plate_control.table

Add green lines (?)

#### 8.1
```diff
@@ -4,6 +4,9 @@ setupOptional(fp_settings)
 #setupOptional(PositionerIndexTable --keep)
 setupOptional(PosMoveDB)
 envSet(PETAL_PATH, ${PRODUCT_DIR}/petal)
+envSet(PECS_CONFIG_FILE, '/data/focalplane/fp_settings/hwsetups/pecs_kpno.cfg')
+envSet(FOCALPLANE_HOME, '/data/focalplane/')
+addAlias(fp_setup, ${PRODUCT_DIR}/pecs/fp_setup.py)
 pathPrepend(PATH, ${PRODUCT_DIR}/bin)
 pathPrepend(PYTHONPATH, ${PRODUCT_DIR}/petal)
 pathPrepend(PYTHONPATH, ${PRODUCT_DIR}/pecs)
```

### pecs/move_to_ranges.py

#### 9.1

Use old mode, i.e. keep exec bit since all other pecs python files have it set

```diff
old mode 100755
new mode 100644
```

### pecs/set_calibrations_example_scale_factors.csv

#### 10.1

Use new mode, i.e. clear exec bit since this is a CSV file

```diff
old mode 100755
new mode 100644
```
