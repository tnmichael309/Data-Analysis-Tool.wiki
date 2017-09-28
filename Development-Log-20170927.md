# Content: Redesign + Restructured the old code
# Design thought:
 1. Impossible to read csv in parallel (only one magnetic head!)
 2. Multiprocessing in processing dataframe in both way (multiprocess since its cpu bound): <br>
      * Process basic info (that need to scan over the all dataframe with): Split dataframe by rows <br>
               > (ex: total row, mem, null_counts)
      * Process column info: Split dataframes by columns <br>
               > (use null counts to judge numerical compact type, check object columns whether suitable to be convert into category type)
    