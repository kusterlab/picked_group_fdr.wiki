### My search was so big that mokapot ran out of memory

You can replace the mokapot with [percolator](http://percolator.ms/). 
1. Download the standalone version: [percolator-noxml.zip](https://github.com/percolator/percolator/releases/download/rel-3-06/percolator-noxml.zip)
2. Unzip the percolator binary in the folder with your `andromeda.tab`
3. Run percolator with the `--subset-max-train` function:
   ```
   ./percolator --weights andromeda_weights.csv -Y \
	--testFDR 0.01 \
	--trainFDR 0.01 \
	--results-psms andromeda_target.psms \
	--decoy-results-psms andromeda_decoy.psms \
	--results-peptides andromeda_target.peptides \
	--decoy-results-peptides andromeda_decoy.peptides \
	--subset-max-train 10000000 \
	andromeda.tab 2> andromeda.log
   ```