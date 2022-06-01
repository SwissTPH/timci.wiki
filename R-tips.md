# How to get LaTeX symbols in tables 


```R
"Average" = ~qwraps2::mean_sd(days, denote_sd = "paren", na_rm = TRUE)
kableExtra::footnote(general = "Mean and standard deviation (SD) are represented by the format \\\\textit{mean (SD)}.",
                      escape = FALSE)
```