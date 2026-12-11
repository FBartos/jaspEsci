# jasp_estimate_r raw data check tables and figures

    Code
      results$results$es_r$data
    Output
      [[1]]
      [[1]]$LL
      [1] -0.04873593
      
      [[1]]$SE
      [1] 0.09430394
      
      [[1]]$UL
      [1] 0.3202831
      
      [[1]]$df
      [1] 107
      
      [[1]]$effect
      [1] "GPA and SWB"
      
      [[1]]$effect_size
      [1] 0.1412964
      
      [[1]]$n
      [1] 109
      
      [[1]]$syx
      [1] 0.7262213
      
      [[1]]$x_variable_name
      [1] "GPA"
      
      [[1]]$y_variable_name
      [1] "SWB"
      
      

---

    Code
      results$results$heTable$data
    Output
      [[1]]
      [[1]]$CI
      [1] "95% CI [-0.04873593, 0.3202831]"
      
      [[1]]$CI_compare
      [1] "The 95% CI contains <i>H</i><sub>0</sub>"
      
      [[1]]$conclusion
      [1] "At α = 0.05, 0.00 remains a plausible value of ρ"
      
      [[1]]$effect
      [1] "GPA and SWB"
      
      [[1]]$null_decision
      [1] "Fail to reject <i>H</i><sub>0</sub>"
      
      [[1]]$null_words
      [1] "0.00"
      
      [[1]]$outcome_variable_name
      [1] "GPA and SWB"
      
      [[1]]$p
      [1] 0.1430481
      
      

# jasp_estimate_r summary data check tables and figures

    Code
      results$results$overviewTable$data
    Output
      NULL

---

    Code
      results$results$es_r$data
    Output
      [[1]]
      [[1]]$LL
      [1] 0.0607124
      
      [[1]]$SE
      [1] 0.1720618
      
      [[1]]$UL
      [1] 0.7663856
      
      [[1]]$df
      [1] 18
      
      [[1]]$effect
      [1] "X variable and Y variable"
      
      [[1]]$effect_size
      [1] 0.5
      
      [[1]]$n
      [1] 20
      
      [[1]]$x_variable_name
      [1] "X variable"
      
      [[1]]$y_variable_name
      [1] "Y variable"
      
      

---

    Code
      results$results$heTable$data
    Output
      [[1]]
      [[1]]$CI
      [1] "95% CI [0.0607124, 0.7663856]"
      
      [[1]]$CI_compare
      [1] "The 95% CI does not contain <i>H</i><sub>0</sub>"
      
      [[1]]$conclusion
      [1] "At α = 0.05, 0.00 is not a plausible value of ρ"
      
      [[1]]$effect
      [1] "X variable and Y variable"
      
      [[1]]$null_decision
      [1] "Reject <i>H</i><sub>0</sub>"
      
      [[1]]$null_words
      [1] "0.00"
      
      [[1]]$outcome_variable_name
      [1] "X variable and Y variable"
      
      [[1]]$p
      [1] 0.02352205
      
      
