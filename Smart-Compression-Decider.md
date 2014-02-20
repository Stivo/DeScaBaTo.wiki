### Why smart compression?
DeScaBaTo can automatically choose a good compression algorithm for each extension. Some filetypes are much better compressible than others, so it is important to use a slow compression algorithm for well compressible files and a fast algorithm or no compression at all for already compressed files. 
Also an algorithm like LZMA may work well for big archives, but compression in DeScaBaTo is always only applied to relatively small blocks with sizes of maybe 100Kb (configurable).

### Test data and analysis
The algorithm is based on a small statistical analysis of the compressibility of 2.5 Gb randomly chosen real life data as found on my computer. I chunked them up into 100 Kbyte blocks and compressed each chunk with 8 algorithms. The raw results of that benchmark, the R scripts to analyze them and the produced graphs are available in [R-files](https://github.com/Stivo/DeScaBaTo/tree/master/R-files). They are the basis for the chosen parameters and the justification for this algorithm.

### Algorithm
The compression decider first looks at the block size:
- if it is smaller than 128 bytes, use no compression algorithm [\[1\]](https://rawgithub.com/Stivo/DeScaBaTo/master/R-files/sizes%20for%200%20to%20127%20byte%20blocks%20(3913%20samples).svg)
- if it is smaller than 2048 bytes, use deflate (seems to work best for small sizes) [\[2\]](https://rawgithub.com/Stivo/DeScaBaTo/master/R-files/sizes%20for%20129%20to%202046%20byte%20blocks%20(11173%20samples).svg)

After this, the used compression algorithm is dependent on the extension. If there is no extension, bzip2 is used. If there is an extension, a sampling is done. The first 31 blocks are compressed with each algorithm. The speeds are measured and the compression ratios recorded. The medians are used, both for speeds and for compression sizes.
The rule to select the winner is:

    The algorithms are sorted from slowest to fastest. The slowest algorithm is selected. A slower algorithm        
    can replace the selected algorithm only if they compress at least 3% better (median) than the currently 
    selected algorithm.

The implementation is [here](https://github.com/Stivo/DeScaBaTo/blob/master/core/src/main/scala/ch/descabato/core/CompressionDeciders.scala).

### Discussion
Advantages:
* Correctly chooses none or a fast algorithm for an incompressible file type
* Prefers faster algorithms if (absolute) difference in ratio is small
* Fast to compute

Disadvantages:
* Assumes that files with same extension have same compressibility, does not take variance into account
* In the case where we have A with speed 1000 and ratio 1, B with speed 999 and ratio 0.98 and C with speed 1 and ratio 0.97 it selects C, even though maybe B would be a better choice. Time is not taken into account in relation to the ratio.

If times were to be taken into account stronger, the faster algorithms would almost always win as the speed differences are several order of magnitudes higher ([\[3\]](https://rawgithub.com/Stivo/DeScaBaTo/master/R-files/compression_speeds.svg), logarithmic scale on y) than the differences in compression ratio.

This scheme may be refined in the future. If anybody knows some research about this topic, I would be interested.

### Practical sidenote
The smart compression may be turned off by supplying a single compression algorithm. Use --compression snappy for a very fast compression algorithm used inside Google which may be faster for small backups and provides reasonable space savings.