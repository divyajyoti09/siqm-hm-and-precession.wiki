\[\[\_TOC\_\]\]

## Common condor commands

1. See the job status: \`condor_q\`
2. Job names/details not fitting on screen: \`condor_q -wide\`
3. Specific job IDs: \`condor_q -nobatch\`
4. Release all the held jobs at once: \`condor_release albert.einstein\`. This applies to other condor commands as well.
5. Remove condor job: \`condor_rm \`

### Comands related to bilby

1. Resume a failed run:

   ```plaintext
   cd path/to/parent/directory/in/which/bilby_pipe/command/was/launched
   condor_submit_dag outdir/submit/dag*.submit 
   ```

## Condor hold solutions

1. Hold reason:

   ```plaintext
   The job attribute OnExitRemove expression 'NumJobCompletions > JobMaxRetries || ExitCode == 0' evaluated to UNDEFINED 
   ```

   Solution:

   ```plaintext
   condor_qedit albert.einstein -constraint 'JobStatus == 5' NumJobCompletions 0 
   condor_release <job-id>
   ```
2. Hold reason:

   ```plaintext
   The system macro SYSTEM_PERIODIC_HOLD expression '(NumShadowExceptions > 20) || (NumShadowStarts > 100)' evaluated to TRUE
   ```

   Solution:

   ```plaintext
   condor_qedit <job-id> NumShadowStarts=0 NumShadowExceptions=0
   condor_release <job-id>
   ```
3. Hold reason:

   ```plaintext
   MemoryUsage 6258 MB > 1.5*RequestMemory 4096 MB
   ```

   Solution:

   ```plaintext
   condor_qedit <job-id> RequestMemory 16384  #or whichever memory value you want to request in MBs
   condor_release <job-id>
   ```

   Additional info on this:
   * Most likely the memory reason is related to post-processing. In that case, the chain which has the same job ID as hold job will be in the post-processing stage. It would've completed sampling but there would be no result file (\`.json\` or \`.hdf5\`) created in the results folder. In this case, requesting memory is fine.
   * In case the above is not true and the chain is still sampling, this can be a memory leak. This would need further investigation.