All user-modifiable settings are stored in the `config.txt` file in the root directory of the software installation (e.g., `~/mali-dual-crispr-pipeline`).  The default configuration file provided at installation includes the following settings:

	[DEFAULT]
	machine_configuration = c4_2xlarge
	
	[c4_2xlarge]
	main_dir: /home/ec2-user
	data_dir: /data
	num_processors: 7
	keep_gzs: False
	# Set-up for directory structure; do not modify unless you are a power user!
	code_dir: ${main_dir}/src/python
	notebook_dir: ${main_dir}/notebooks
	libraries_dir: ${main_dir}/library_definitions
	raw_data_dir: ${data_dir}/raw
	interim_data_dir: ${data_dir}/interim
	processed_data_dir: ${data_dir}/processed
	
	[count_pipeline]
	full_5p_r1: TATATATCTTGTGGAAAGGACGAAACACCG
	full_5p_r2: CCTTATTTTAACTTGCTATTTCTAGCTCTAAAAC
	full_3p_r1: GTTTCAGAGCTATGCTGGAAACTGCATAGCAAGTTGAAATAAGGCTAGTCCGTTATCAACTTGAAAAAGTGGCACCGAGTCGGTGCTTTTTTGTACTGAG
	full_3p_r2: CAAACAAGGCTTTTCTCCAAGGGATATTTATAGTCTCAAAACACACAATTACTTTACAGTTAGGGTGAGTTTCCTTTTGTGCTGTTTTTTAAAATA
	len_of_seq_to_match = 19
	num_allowed_mismatches = 1
	# Set-up for pipeline notebooks; do not modify unless you are a power user!
	notebook_basenames_list: Dual CRISPR 1-Construct Scaffold Trimming.ipynb,Dual CRISPR 2-Constuct Filter.ipynb,Dual CRISPR 3-Construct Counting.ipynb,Dual CRISPR 4-Count Combination.ipynb,Dual CRISPR 5-Count Plots.ipynb
	
	[score_pipeline]
	time_prefixes: T,D
	min_count_limit: 10
	max_fraction_acceptable_spline_density_diff: 0.02
	max_fraction_counts_excluded: 0.95
	use_seed = False
	num_iterations = 1000
	# Set-up for pipeline notebooks; do not modify unless you are a power user!
	notebook_basenames_list: Dual CRISPR 6-Scoring Preparation.ipynb,Dual CRISPR 7-Abundance Thresholds.ipynb,Dual CRISPR 8-Construct Scoring.ipynb

	[test]
	use_seed = True
	num_iterations = 2