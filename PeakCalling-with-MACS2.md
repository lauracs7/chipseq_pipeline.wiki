A commonly used tool for identifying transcription factor binding sites is named Model-based Analysis of ChIP-seq (MACS). The MACS algorithm captures the influence of genome complexity to evaluate the significance of enriched ChIP regions. Although it was developed for the detection of transcription factor binding sites it is also suited for larger regions.

MACS improves the spatial resolution of binding sites through combining the information of both sequencing tag position and orientation. MACS can be easily used either for the ChIP sample alone, or along with a control sample which increases specificity of the peak calls. The MACS workflow is depicted below. In this lesson, we will describe the steps in more detail.

MACS provides different options for dealing with duplicate tags at the exact same location, that is tags with the same coordination and the same strand. The default is to keep a single read at each location. The auto option, which is very commonly used, tells MACS to calculate the maximum tags at the exact same location based on binomal distribution using 1e-5 as the pvalue cutoff. An alternative is to set the all option, which keeps every tag. If an integer is specified, then at most that many tags will be kept at the same location. This redundancy is consistently applied for both the ChIP and input samples.

**PARAMETERS**

There are seven major functions available in MACS2 serving as sub-commands. Callpeak is the main function in MACS2 and can be invoked by typing `macs2 callpeak`. If you type this command without parameters, you will see a full description of commandline options. Here is a shorter list of the commonly used ones:

**Input file options**


`-t`: The IP data file (this is the only REQUIRED parameter for MACS)

`-c`: The control or mock data file

`-f`: format of input file; Default is “AUTO” which will allow MACS to decide the format automatically.

`-g`: mappable genome size which is defined as the genome size which can be sequenced; some precompiled values provided.

**Output arguments**


`--outdir`: MACS2 will save all output files into speficied folder for this option

`-n`: The prefix string for output files

`-B/--bdg`: store the fragment pileup, control lambda, -log10pvalue and -log10qvalue scores in bedGraph files
Shifting model arguments

`-s`: size of sequencing tags. Default, MACS will use the first 10 sequences from your input treatment file to determine it

`--bw`: The bandwidth which is used to scan the genome ONLY for model building. Can be set to the expected sonication fragment size.

`--mfold`: upper and lower limit for model building

**Peak calling arguments**


`-q`: q-value (minimum FDR) cutoff

`-p`: p-value cutoff (instead of q-value cutoff)

`--nolambda`: do not consider the local bias/lambda at peak candidate regions

`--broad`: broad peak calling

**Output files**

_peaks.narrowPeak: BED6+4 format file which contains the peak locations together with peak summit, pvalue and qvalue

_peaks.xls: a tabular file which contains information about called peaks. Additional information includes pileup and fold enrichment

_summits.bed: peak summits locations for every peak. To find the motifs at the binding sites, this file is recommended

_model.R: an R script which you can use to produce a PDF image about the model based on your data and cross-correlation plot

_control_lambda.bdg: bedGraph format for input sample

_treat_pileup.bdg: bedGraph format for treatment sample