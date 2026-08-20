Here, you can read about the details of each step in the pipeline. The general order of steps is: 

1. Parse the samplesheet and check required inputs, depending on the specified configuration
2. If `--bias_only`: run the `BIAS_DIAGNOSTICS` subworkflow and exit
3. Else: call the `DATA_PREP` subworkflow:
    1. Run `FETCH_DATA` once to fetch sequence, species, and GO annotations from UniProt for all rows in the samplesheet where none have been precomputed (combined)
    2. Get the lengths of the sequences for the normalized bitscore computation
    3. Subset the fetched UniProt data so that each row gets its own sequence, species, and GO annotations file containing only the dataset's proteins
4. If `--split_only` has not been specified, which requires precomputed partitions and node mappings, call the `CLUSTERING` subworkflow
    1. For all datasets without a presupplied similarity matrix, call `RUN_BLAST` to obtain one
    2. If the `split_method` is not random, turn the similarity matrix into Metis format (`MAKE_METIS`) and `RUN_KAHIP`, either with k=3 or k=100, depending on the `split_method`
5. Call the `SPLIT_POSITIVES` subworkflow
    1. Depending on the `split_mode`, we call `SPLIT_RANDOM` (random), `SORT_PPIS` (kahip), or `SOLVE_ILP` (ilp)
    2. For the nonrandom split modes, we call `CDHIT2D` between train/val and train/test, followed by `REMOVE_REDUNDANT`
6. Call the `SAMPLE_NEGATIVES` subworkflow
    1. Depending on the `negative_sampling_method`, we either call `SAMPLE_NEGATIVES_ILP` or `SAMPLE_NEGATIVES_DEGREE`. The latter can also sample uniformly.
    2. The uniform sampler is always called to make the realistic 1:10 balanced dataset
7. If `--split_only`, exit here. Else:
    1. If no embeddings are precomputed, we call `EMBED_SEQUENCES` (esm2 or prott5). 
    2. Then, call `TRAIN_CLASSIFIER` to train a baseline Random Forest Classifier that takes concatenated embeddings as input.
    3. Run the `BIAS_DIAGNOSTICS` 
8. Collect everything for the final report
    1. Collect the results of all bias analyses (`COLLECT_BIAS`)
    2. Compute a `SIMILARITY_HEATMAP` for sanity checking
    3. Write a `MULTIQC` report