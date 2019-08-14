**Para crear un Proyecto con Autentication: <br/>**
dotnet new webapp -o Modular.Modules.Core --auth individual

**Para eliminar una base de datos en Azure Data Studio (cualquiera) : <br/>** <p>Esto por problemas con EF y el ModelBuilder</p>
     USE master;<br>
     GO<br>
     ALTER DATABASE shopcartdb 
     SET SINGLE_USER 
     WITH ROLLBACK IMMEDIATE;<br>
     GO<br>
     DROP DATABASE shopcartdb;<br>
<br>
     Create database shopcartdb;

 
