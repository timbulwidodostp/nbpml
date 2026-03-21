# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Negative Binomial Pseudo Maximum Likelihood (NBPML) Use nbpml (gravity) With (In) R Software
install.packages("gravity")
library("gravity")
# Estimation Negative Binomial Pseudo Maximum Likelihood (NBPML) Use nbpml (gravity) With (In) R Software
nbpml = read.csv("https://raw.githubusercontent.com/timbulwidodostp/nbpml/main/nbpml/nbpml.csv",sep = ";")
nbpml$lgdp_o <- log(nbpml$gdp_o)
nbpml$lgdp_d <- log(nbpml$gdp_d)
nbpml <- nbpml(dependent_variable = "flow", dist = "distw", additional_regressors = c("rta", "lgdp_o", "lgdp_d"), vce_robust = TRUE, data = nbpml)
summary(nbpml)
# Negative Binomial Pseudo Maximum Likelihood (NBPML) Use nbpml (gravity) With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished
