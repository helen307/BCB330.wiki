# Summary
## Agilent

| TISSUE | SERIES | CHECK LIST |
| ------------- | ------------- | ------------- |
| bone | GSE28423 | ok, only known |
| bone marrow| GSE31376 | ok, only known |
| heart | GSE28954 | novel + known |
| kidney | GSE28283| novel + known |
| lung | GSE48414 | novel + known |
| mammary gland | GSE45666 | novel + known |
| ovary | GSE48485 | novel + known |
| pancreas | GSE43796 | novel + known |
| placenta | GSE29100 | only known |
| prostate | GSE64318 | too biased |
| salivary gland | GSE41268 | novel + known |
| skeletal muscle | GSE68224 | too biased |

## miR-seq

| TISSUE | SERIES | PROCESSING |
| ------------- | ------------- | ------------- |
| adrenal gland | GSE105967/GSE105337 | |
| brain | GSE68189 | |
| testes | GSE59267 | |

# Selection ...
| TISSUE | SERIES | PLATFORM | METHOD | NORMAL SAMPLES | # hsa miR | fixed? | normalized?|
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| adipose tissue ✔ | GSE45159 | | Hi-seq | | | | |
| adrenal gland ✖ | GSE105967/GSE105337 | | miRNA-seq | | | | |
| bone | GSE28423 | GPL8227 | Agilent | 4 | 11569 | ✔ | quantile | no novel |
| bone marrow | GSE31376 | GPL8227 | Agilent | 13 | 11569 | BIASED | quantile |
| brain ✔ | GSE68189 | | miRNA-seq | | | | |
| heart | GSE28954 | GPL10850 | Agilent | 7 | 13616 | ✔ | quantile |
| kidney | GSE28283 | GPL10850 | Agilent | 3 | 13616 | ✔ | quantile |
| lung | GSE48414 | GPL16770 | Agilent | 9 | 48200 | BIASED(sd 2.48998) | GS 90|
| lung ✔ | gse83527 | | miRNA-seq | | | | |
| mammary gland | GSE45666 | GPL14767| Agilent | 15 | 13616 | BIASED(sd 4.335634) | No, quantile by me |
| ovary | GSE48485 | GPL14943 | Agilent | 5 | 14192 | ✔ | Agilent Feature Extraction default normalized signal |
| pancreas | GSE43796 | GPL15159 | Agilent | 5 | 48200 | ✔ | quantile |
| placenta | GSE29100 | GPL9081 | Agilent | 6 | 9800 | ✔ | No |
| prostate | GSE64318 | GPL8227 | Agilent | 28 | 11569 | sd: 5.204761, prolly bc EA/AA? | quantile(GS) |
| prostate ✖ | GSE88094/GSE88227 | | miRNA-seq | | | | |
| salivary gland | GSE41268 | GPL10850 | Agilent | 3 | 13616 | ✔ | quantile |
| skeletal muscle | GSE68224 | | Agilent | | | |
| testes ✔ | GSE59267 | | Hiseq | | | |
# Absolutely no results for..
| TISSUE | SERIES |
| ------------- | ------------- |
| amygdala |  |
| dorsa root ganglia |  |
| pituitary gland |  |
| small intestine |  |
| spleen |  |
| uterus |  |