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
* Include ggplot
`demography%>%group_by(Country= occr_country)%>% #grouped by country
           summarize(Total=n())%>%    # found the count for each country
           arrange(desc(Total))%>%    # sorted them in descending order
           filter(Country!='')%>%     # removed reports that does not have country information
           head(10)%>%                   # took the top ten
           mutate(Country = factor(Country,levels = Country[order(Total,decreasing =F)]))%>%
        ggplot(aes(x=Country,y=Total))+geom_bar(stat='identity',color='skyblue',fill='#b35900')+
           xlab("")+ggtitle('Top ten countries with highest number of adverse event reports')+
           coord_flip()+ylab('Total number of reports')`