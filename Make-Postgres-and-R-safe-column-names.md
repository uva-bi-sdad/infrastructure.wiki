`library(data.table)`
`library(magrittr)`

`deed_cols <- fread("/project/biocomplexity/sdad/projects-active/usda/bb/original/corelogic/corelogic_usda/deed/corelogic-USDA_Deed_cols.txt") %>% `
  `colnames() %>% `
  `make.names() %>% `
  `gsub("\\.", "_", .) %>% `
  `tolower() %>% paste0("\"", ., "\"", " varchar")`