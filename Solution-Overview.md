# Solution Overview

![SolutionOverview](/wiki/images/SolutionOverview.png)

The Group Activities bot has following main components –

 - Group Activities bot: The app service implements the bot and messaging extension experience by providing end points for user communication.
 - Azure table storage: Table storage is used to store group activity data and team users mapped to each group.
 - Microsoft Graph APIs: The app leverages Microsoft Graph APIs for [Create channel](https://docs.microsoft.com/ko-kr/graph/api/channel-post?view=graph-rest-beta&tabs=http), [Get channel list](https://docs.microsoft.com/en-us/graph/api/channel-list?view=graph-rest-1.0&tabs=http), [List owners](https://docs.microsoft.com/en-us/graph/api/group-list-owners?view=graph-rest-1.0&tabs=http) etc.

### Group Activities Bot
App service will host one web app built on ASP.NET CORE 2.1 for running bot service. Azure bot service is developed using BOT SDK v4.

The app majorly performs below actions -

- Provides user sign in flow using Bot service AAD v2 connection settings to get all users in team

- Gets logged in users role in team
- Gets list of existing channels in team and creates new channels using [Create channel](https://docs.microsoft.com/ko-kr/graph/api/channel-post?view=graph-rest-beta&tabs=http) Graph API. Uses delegated permission to create standard and public channels. Application will use AAD app registration and graph scope which requires tenant admin approval to perform channel creation operation.

- Group activity notifications are send to users till the date entered by user while creating the group activity.A background job is scheduled that sends the notification at 10 am (UTC Timezone) and 5 pm (UTC Timezone).

- Application fetch data from azure table storage to show recent group creation activities in Messaging Extension. More details on table schema can be found at [data store](**TODO:Paste the url**) section.

- Task module is invoked for creating groups and channels by clicking on the ‘+’ icon of the associated messaging extension and through a message action by clicking the ellipses on any active conversation in the General channel. Task module renders an adaptive card.

### Azure table storage

Azure table storage to store group activity data and user to group mapping. Details are provided in section [Data stores](**TODO:Paste the url**).

### Microsoft graph APIs
Application creates private and public channels which requires delegated permission and requires tenant admin to provide consent.

|Sr. No.| Use Case | API|  Delegated permissions| API version
|--|--|--|--|--|
| 1. | Create channel | POST [https://graph.microsoft.com/beta/teams/{id}/channels](https://graph.microsoft.com/beta/teams/%7bid%7d/channels) | Group.ReadWrite.All| Beta
|2. | [Get list of existing channels](https://docs.microsoft.com/en-us/graph/api/channel-list?view=graph-rest-beta&tabs=http)|GET [https://graph.microsoft.com/beta/teams/{id}/channels](https://graph.microsoft.com/beta/teams/%7bid%7d/channels)| Group.Read.All| Beta
|3. | Get owners of team| GET [https://graph.microsoft.com/v1.0/groups/{id}/owners](https://graph.microsoft.com/v1.0/groups/%7bid%7d/owners)|Group.Read.All, User.Read.All| V1.0



The known limitations are –

- Private channel has a threshold limit of 30 to be created in one team
- Standard channel has a threshold limit of 200 to be created in one team
- Channels once deleted will go to 30 days soft delete period, but graph APIs doesn’t provide details on such channels
- Application will not be able to tell if channels are deleted recently and eats up the capacity limit of team
- Bot cannot be a part of private channels
