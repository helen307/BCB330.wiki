[simple db](https://datascienceplus.com/working-with-databases-in-r/)
# Create a database
* `my_database <- src_sqlite("db_name", create = TRUE)`
# Put data in the database
* `copy_to(my_database,my_file,temporary = FALSE)`
# Connect to database
* `my_db <- src_sqlite("db_name", create = FALSE)`
* To list tables in the database: `src_tbls(my_db)`
* Query the database
* `filtered = tbl(my_db,"my_file")`
* Inspect data: `head(filtered,3)`
# Using the database for the 3 functions
`demography%>%group_by(Country= occr_country)%>% 
           summarize(Total=n())%>%      
           arrange(desc(Total))%>%       
           filter(Country!='')%>% head(10)`
* Include ggplot also possible
* [CRUD APP](https://ipub.com/shiny-crud-app/)