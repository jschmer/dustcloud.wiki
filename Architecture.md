# Current architecture
![](https://github.com/jschmer/dustcloud/blob/docs/dustcloud_overview.png)

# Vision
Get rid of the direct database connection between "Dustcloud web UI" and "SQL database". "Dustcloud Server" can then deploy its own small database (e.g. Sqlite) to store data and the client doesn't need to know about it.
All needed communication is instead handled via "Command Server" and its REST API. That will allow us to easily develop any apps (HTML+javascript, C#, whatever) using the dustcloud REST API without having a direct database connection.
That also allows us to easily run dustcloud on the vacuum itself because we don't need a full blown database anymore.

![](https://github.com/jschmer/dustcloud/blob/docs/dustcloud_vision.png)