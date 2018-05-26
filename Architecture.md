![](https://github.com/jschmer/dustcloud/blob/docs/dustcloud_overview.png)

Vision: Get rid of the direct database connection between "Dustcloud web UI" and "SQL database". Instead handle all needed communication via "Command Server" and its REST API. That will allow us to easily develop any apps (HTML+javascript, C#, whatever) using the dustcloud REST API.