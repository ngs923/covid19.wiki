# SARS-CoV-2 HaploGraph

## Introduction

SARS-CoV-2 HaploGraph visualizes the emergence timing and geographical transmission of the SARS-CoV-2 haplotypes from the 2nd to 5th epidemic waves in Japan using genome data obtained from GISAID as of June 4, 2022. For each epidemic wave, one ancestral haplotype was determined, and evolutionary dynamics of SARS-CoV-2 haplotypes were shown for each prefecture in Japan by tracking nucleotide substitutions, insertions, and deletions.

## Usage
<img width="960" alt="Fig1" src="https://user-images.githubusercontent.com/35960727/219287382-1e1f34a5-63a2-4309-a947-a574d8226bff.png">


In the SARS-CoV-2 HaploGraph webpage, from the "Change dataset" on the top menu bar, the dataset for an epidemic wave can be selected. Two datasets are available for each wave: “All” and “50%”. Note that "All" is only available for the GitHub version. “All” contains all haplotypes, and “50%” includes all haplotypes up to the smallest frequency haplotype whose sum exceeds 50% when all frequencies are ordered from highest to lowest. Then, the “Select haplotype(s)”, one or more haplotype(s) can be selected. 

The X-axis or Y-axis indicates the sampling date or prefecture. In each prefecture (47 prefectures in total), the dots indicate the earliest or the latest sampled dates, and they are connected with a line the thickness of which is correlated with the number of entries sampled in that prefecture. A schematic representation of the SARS-CoV-2 genome is shown in a colored bar. 

On the genome bar, the gray diamonds indicate the genomic locations of the mutations contained in the reference haplotype of the selected wave. The grey pins above the genome bar indicate the schematic genomic location of the mutation(s) contained in the selected haplotype(s): “1.1” shown in the grey dots and line in this figure indicates SNVs compared to the reference haplotype of each epidemic wave. 

The 6 boxes under the genome bar describe: 1) “Haplotype”, the wave and haplotype name; 2) “Prefecture”, the prefecture where the haplotype was sampled; 3) “First day”, the earliest date, and 4) “Last day”, the latest date of the entries sampled in the prefecture; 5) “Duration”, the time span by day(s); and 6) “Total”, the total number entries of the haplotypes sampled in the prefecture. 

These particulars change when a different prefecture within its “Duration” period is touched by the cursor. When the "Trace" option is on, the earliest entries of different prefectures would be connected by line in time order. However, it doesn't mean that those earliest entries were related during the spread of the haplotype. When the “Lineage” option is on, the entries of ancestral haplotypes of the selected haplotype would appear and be connected with dashed lines. In this figure, the earliest or latest entry of the haplotype “1” is surrounded by a square or a circle of the same color as the haplotype. Note that this is not by the function of the viewer. The colors for displaying the selected haplotypes are adopted randomly by the viewer.

## Data used

GISAID EpiCoV data downloaded as of June 4, 2022 was used. Japan-related SARS-CoV-2 genomes were extracted based on the annotation in the metadata files. 

## Reference

Please see the following paper for the details of this website:

(Preprint) 
So Nakagawa, Toshiaki Katayama, Lihua Jin, Jiaqi Wu, Kirill Kryukov, Rise Oyachi, Junko S Takeuchi, Takatomo Fujisawa, Satomi Asano, Momoka Komatsu, Jun-ichi Onami, Takashi Abe, Masanori Arita.
SARS-CoV-2 HaploGraph: visualization of SARS-CoV-2 haplotypes spread in Japan. Jxiv.


## Acknowledgement

We gratefully acknowledge all data contributors: scientists and medical staff, their originating laboratories responsible for obtaining the specimens, and their submitting laboratories for generating the genetic sequence and metadata and sharing via the GISAID Initiative: [[doi.org/10.55876/gis8.221004wz|http://doi.org/10.55876/gis8.221004wz]]

This work was supported by the JST CREST JPMJCR20H6 and JPMJCR20H1 and by AMED JP20he0622043 and JP20fk0108536.