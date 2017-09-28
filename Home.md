# Content: Redesign + Restructured the old code
# Design thought:
 1. *Impossible to read csv in parallel (only one magnetic head!)
 2. Multiprocessing in processing dataframe in both way (**multiprocess since its cpu bound):
      a. Process basic info (that need to scan over the all dataframe with): Split dataframe by rows
           (ex: total row, mem, null_counts)
      b. Process column info: Split dataframes by columns
           (use null counts to judge numerical compact type, check object columns whether suitable to be convert into 
              category type)
    