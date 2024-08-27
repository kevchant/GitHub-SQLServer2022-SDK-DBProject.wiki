You can look to perform Unit Testing whilst your GitHub Actions workflow is running.

Microsoft provides documentation about [verifying Database Code by Using SQL Server Unit Tests](https://learn.microsoft.com/en-us/sql/ssdt/verifying-database-code-by-using-sql-server-unit-tests?view=sql-server-ver16&WT.mc_id=DP-MVP-5004032%3Fview%3Dsql-server-ver16) using Visual Studio.

However, you can also look to use the popular [tSQLt Unit Testing framework](https://tsqlt.org/) instead. 

Nikolai Thomassen wrote a great blog post on how to perform [Azure SQL unit testing with tSQLt using Azure DevOps](https://nikolaithomassen.com/2019/02/26/azure-sql-unit-testing-with-tsqlt-using-azure-devops/). In that post Nikola shows you how you can create a second database project solely that contains solely your tSQLt objects. Which provides you the flexibility to deploy as an additional project as required.

In addition, Sander Stad covered tSQL in a session called [Start to See With tSQLt](https://www.youtube.com/watch?v=tDKVMLOgCvc).

Those working with Azure DevOps as well can also look to use [Azure Test Plans with GitHub](https://www.kevinrchant.com/2022/04/18/more-tips-about-using-azure-test-plans-with-github/).

