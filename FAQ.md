### My search was so big that mokapot ran out of memory

You can replace the mokapot with [percolator](http://percolator.ms/). 
1. Download the standalone version: [percolator-noxml.zip](https://github.com/percolator/percolator/releases/download/rel-3-06/percolator-noxml.zip)
2. Unzip the percolator binary in the folder with your `andromeda.tab`
3. Run percolator with the `--subset-max-train` function:
   ```
   ./percolator --weights andromeda_weights.csv -Y \
	--testFDR 0.01 \
	--trainFDR 0.01 \
	--results-psms andromeda.mokapot.psms.txt \
	--decoy-results-psms andromeda.mokapot.decoys.psms.txt \
	--results-peptides andromeda.mokapot.peptides.txt \
	--decoy-results-peptides andromeda.mokapot.decoys.peptides.txt \
	--subset-max-train 10000000 \
	andromeda.tab 2> andromeda.log
   ```