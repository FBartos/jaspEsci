# jasp_estimate_rdiff_two raw data check tables and figures

    Code
      results$results$es_r$data
    Output
      [[1]]
      [[1]]$LL
      [1] 0.04928327
      
      [[1]]$SE
      [1] 0.1465841
      
      [[1]]$UL
      [1] 0.6305178
      
      [[1]]$df
      [1] 33
      
      [[1]]$effect
      [1] "Male"
      
      [[1]]$effect_size
      [1] 0.3811499
      
      [[1]]$n
      [1] 35
      
      [[1]]$x_variable_name
      [1] "GPA"
      
      [[1]]$y_variable_name
      [1] "SWB"
      
      
      [[2]]
      [[2]]$LL
      [1] -0.251754
      
      [[2]]$SE
      [1] 0.1169689
      
      [[2]]$UL
      [1] 0.2049798
      
      [[2]]$df
      [1] 72
      
      [[2]]$effect
      [1] "Female"
      
      [[2]]$effect_size
      [1] -0.02484472
      
      [[2]]$n
      [1] 74
      
      [[2]]$x_variable_name
      [1] "GPA"
      
      [[2]]$y_variable_name
      [1] "SWB"
      
      

---

    Code
      results$results$es_r_difference$data
    Output
      [[1]]
      [[1]]$LL
      [1] 0.04928327
      
      [[1]]$UL
      [1] 0.6305178
      
      [[1]]$df
      [1] 33
      
      [[1]]$effect
      [1] "Male"
      
      [[1]]$effect_size
      [1] 0.3811499
      
      [[1]]$n
      [1] 35
      
      [[1]]$x_variable_name
      [1] "GPA"
      
      [[1]]$y_variable_name
      [1] "SWB"
      
      
      [[2]]
      [[2]]$LL
      [1] -0.251754
      
      [[2]]$UL
      [1] 0.2049798
      
      [[2]]$df
      [1] 72
      
      [[2]]$effect
      [1] "Female"
      
      [[2]]$effect_size
      [1] -0.02484472
      
      [[2]]$n
      [1] 74
      
      [[2]]$x_variable_name
      [1] "GPA"
      
      [[2]]$y_variable_name
      [1] "SWB"
      
      
      [[3]]
      [[3]]$LL
      [1] 0.002318067
      
      [[3]]$UL
      [1] 0.7431476
      
      [[3]]$df
      [1] ""
      
      [[3]]$effect
      [1] "Male  -  Female"
      
      [[3]]$effect_size
      [1] 0.4059946
      
      [[3]]$n
      [1] ""
      
      [[3]]$x_variable_name
      [1] "GPA"
      
      [[3]]$y_variable_name
      [1] "SWB"
      
      

---

    Code
      results$results$heTable$data
    Output
      [[1]]
      [[1]]$CI
      [1] "95% CI [0.002318067, 0.7431476]"
      
      [[1]]$CI_compare
      [1] "The 95% CI does not contain <i>H</i><sub>0</sub>"
      
      [[1]]$conclusion
      [1] "At α = 0.05, 0.00 is not a plausible value of Ͱ<sub>diff</sub>"
      
      [[1]]$effect
      [1] "Male  -  Female"
      
      [[1]]$null_decision
      [1] "Reject <i>H</i><sub>0</sub>"
      
      [[1]]$null_words
      [1] "0.00"
      
      [[1]]$outcome_variable_name
      [1] "GPA and SWB"
      
      [[1]]$p
      [1] 0.04528963
      
      

# jasp_estimate_rdiff_two summary data check tables and figures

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
      [1] "Reference level"
      
      [[1]]$effect_size
      [1] 0.5
      
      [[1]]$n
      [1] 20
      
      [[1]]$x_variable_name
      [1] "X variable"
      
      [[1]]$y_variable_name
      [1] "Y variable"
      
      
      [[2]]
      [[2]]$LL
      [1] 0.4445258
      
      [[2]]$SE
      [1] 0.1003694
      
      [[2]]$UL
      [1] 0.8913751
      
      [[2]]$df
      [1] 18
      
      [[2]]$effect
      [1] "Comparison level"
      
      [[2]]$effect_size
      [1] 0.75
      
      [[2]]$n
      [1] 20
      
      [[2]]$x_variable_name
      [1] "X variable"
      
      [[2]]$y_variable_name
      [1] "Y variable"
      
      

---

    Code
      results$results$es_r_difference$data
    Output
      [[1]]
      [[1]]$LL
      [1] 0.4445258
      
      [[1]]$UL
      [1] 0.8913751
      
      [[1]]$df
      [1] 18
      
      [[1]]$effect
      [1] "Comparison level"
      
      [[1]]$effect_size
      [1] 0.75
      
      [[1]]$n
      [1] 20
      
      [[1]]$x_variable_name
      [1] "X variable"
      
      [[1]]$y_variable_name
      [1] "Y variable"
      
      
      [[2]]
      [[2]]$LL
      [1] 0.0607124
      
      [[2]]$UL
      [1] 0.7663856
      
      [[2]]$df
      [1] 18
      
      [[2]]$effect
      [1] "Reference level"
      
      [[2]]$effect_size
      [1] 0.5
      
      [[2]]$n
      [1] 20
      
      [[2]]$x_variable_name
      [1] "X variable"
      
      [[2]]$y_variable_name
      [1] "Y variable"
      
      
      [[3]]
      [[3]]$LL
      [1] -0.1553094
      
      [[3]]$UL
      [1] 0.7114764
      
      [[3]]$df
      [1] ""
      
      [[3]]$effect
      [1] "Comparison level  -  Reference level"
      
      [[3]]$effect_size
      [1] 0.25
      
      [[3]]$n
      [1] ""
      
      [[3]]$x_variable_name
      [1] "X variable"
      
      [[3]]$y_variable_name
      [1] "Y variable"
      
      

---

    Code
      results$results$heTable$data
    Output
      [[1]]
      [[1]]$CI
      [1] "95% CI [-0.1553094, 0.7114764]"
      
      [[1]]$CI_compare
      [1] "The 95% CI contains <i>H</i><sub>0</sub>"
      
      [[1]]$conclusion
      [1] "At α = 0.05, 0.00 remains a plausible value of Ͱ<sub>diff</sub>"
      
      [[1]]$effect
      [1] "Comparison level  -  Reference level"
      
      [[1]]$null_decision
      [1] "Fail to reject <i>H</i><sub>0</sub>"
      
      [[1]]$null_words
      [1] "0.00"
      
      [[1]]$outcome_variable_name
      [1] "X variable and Y variable"
      
      [[1]]$p
      [1] 0.216779
      
      
