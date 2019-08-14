Select two parameters, `TB_risk_global` and `TB_risk_household` and print them side by side for all of the `.json` files in a directory. Not meant to work with a collated `.json` file containing many RunSheets.

```bash
jq -c 'map(select(."short-name" == "TB_risk_global" or 
                  ."short-name" == "TB_risk_household")."parameter-1") | .[0,1]'
   *.json |
paste -d, - -
```
Look at the twelfth year of data for `hivPositive.csv` and `populationSize.csv`, and divide these two values to get prevalence data. Do this for all runs whose results are contained in the folder. Print all of these values out along with their associated run.

```bash
seq $NRUNS |
  parallel -j1 'cat {}/hivPositive.csv {}/populationSize.csv | 
                grep "12," | 
                paste -d, - -' |
  awk -v OFS=, -v FS=, '{print NR,$3/$6}' | 
  column -ts,
```