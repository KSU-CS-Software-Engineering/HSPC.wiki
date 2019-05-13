To install MSSQL container on Docker, follow the directions below:  

This command installs the latest MSSQL Server on Docker:  
`sudo docker pull mcr.microsoft.com/mssql/server:2017-latest`  

This command runs the installed MSSQL Server:  
`sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=hspc2018!" -p 1433:1433 --name=hspc_database -d mcr.microsoft.com/mssql/server:2017-latest`  