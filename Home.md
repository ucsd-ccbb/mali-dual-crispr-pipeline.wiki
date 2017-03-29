# Library Definition Files

The dual CRISPR screen analysis pipeline requires the user to specify information about the library of dual CRISPR constructs used in the screen. This information is provided in a library definition file, a specially formatted tab-delimited text file, which is then placed in the library_definitions directory. A library definition file should begin with three lines formatted like those below:

	# library_name = CV4                                            
	# min_trimmed_grna_len = 19                                         
	# max_trimmed_grna_len = 21
	
These lines begin with a `#` and then contain the relevant settings for the library. The first, library\_name, is a name for the library that the user will specify when running the pipeline; since it will be input at the command line, keep it short and easy to type! The library name must be unique, as the pipeline does not allow more than one library file to contain the same library name. min\_trimmed\_grna\_len and max\_trimmed\_grna\_len specify the minimum and maxiumum allowable lengths for a detected gRNA sequence after trimming the scaffold sequences off a read. These values are inclusive (e.g., in this example, a remaining gRNA sequence of 19 bases, or one of 21 bases, would be retained). Any read whose remaining gRNA sequence is outside of these values after scaffold trimming will be discarded from further analysis.

Immediately after the three settings lines comes a header line. It must begin with the following seven columns, with these column names and in this order:

	construct_id    target_a_id probe_a_id  probe_a_seq target_b_id probe_b_id  probe_b_seq
	
Additional columns may be included in the file after probe\_b\_seq, but will be ignored by the dual CRISPR pipeline code.

After the header line comes one row for each construct in the library. Each column in a row should contain specific contents:

* `construct_id`: the unique name of the construct, specified in the format probe_a_id__probe_b_id (e.g., `SMARCA4_chr19_11094819__BRD4_chr19_15376361`, or `NonTargetingControlGuideForHuman0352__SETD2_chr3_47142972`)
* `target_a_id`: the identifier for the probe's target, usually a gene symbol (e.g., `SMARCA4`, `BRD4`, `SETD2`, `NonTargetingControlGuideForHuman0412`, etc.)
* `probe_a_id`: the identifier for a specific probe, e.g., `SMARCA4_chr19_11094819`, `BRD4_chr19_15376361`, NonTargetingControlGuideForHuman0352`, `SETD2_chr3_47142972`, etc.)
* `probe_a_seq`: the DNA-alphabet sequence of the gRNA of probe A, e.g. `TTCAGGGGAAGTATTACAAA`, `AAActgcaTAGCAAGTTgA`, etc.  Sequences may include only canonical DNA bases (A, C, G, and T).  While both upper and lower-case letters may be included, the sequence will be converted to all upper-case before use in the pipeline.
* 
The specifications for target\_b\_id, probe\_b\_id, and probe\_b\_seq mirror those of target\_a\_id, probe\_a\_id, and probe\_a\_seq given above.

Note that construct ids must be unique, and therefore should occur only once in a library file. Probe ids must also be unique to their sequences and vice versa, meaning that although a given probe id-sequence pair may (and usually will) occur multiple times in a file, a given probe id must never be paired with more than one sequence in the same file, or a given sequence paired with more than one probe id.

The pipeline software supports multiple library definitions. Once a library definition file for a new library has been created according to the specifications above, it need only be placed in the ~/mali-dual-crispr-pipeline/library_definitions folder. Each time the pipeline is run, it examines the contents of this folder in order to determine which library file contains the library with the name provided by the user at run-time.

A small test library with only thirty constructs, named `test_library.txt`, is installed in the `library_definitions` folder during installation.  This file not only serves as an example of the correct format for a library definition file, but is also used as input when running test data through either the count or score pipeline.
