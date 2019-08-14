```bash
jq -c 'map(select(."short-name" == "TB_risk_global" or 
                  ."short-name" == "TB_risk_household")."parameter-1") | .[0,1]'
   *.json |
paste -d, - -
```