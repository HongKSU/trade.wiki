esttab, ///
 cells("sum(fmt(%13.0fc)) mean(fmt(%13.2fc)) sd(fmt(%13.2fc)) min max count") nonumber ///
  nomtitle nonote noobs label collabels("Sum" "Mean" "SD" "Min" "Max" "N")
  
  esttab using "./result/table1.tex", replace ////
 cells("sum(fmt(%13.0fc)) mean(fmt(%13.2fc)) sd(fmt(%13.2fc)) min max count") nonumber ///
  nomtitle nonote noobs label booktabs f ///
  collabels("Sum" "Mean" "SD" "Min" "Max" "N")
  
   estpost tabstat  total_imp_val imp91_ind exp91_ind vship ip,  c(stat) stat(mean sd min max n)
   
   esttab using "./result/ChinaOnly1.tex", replace ////
 cells("mean(fmt(%13.4fc)) sd(fmt(%13.4fc)) min max count") nonumber ///
  nomtitle nonote noobs label booktabs f ///
  collabels("Mean" "SD" "Min" "Max" "N")