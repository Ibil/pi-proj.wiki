
The elastic indexes have a direct mapping to the web app document model.
        
    Indexes:
	    users
            // each user is represented by 
            {
                bearerToken: crypto.randomUUID()
                userName,
                password // cyphered
            }
	    groups
            // each group is represented by 
            {
                id: newGroupId,
                bearerToken: bearerToken,// used to identify the user who owns this group
                name: name,
                description: description,
                games: []
            }
    // each game is represented by :
    {
        gameId : gameId,
        gameName : gameName 
    }

On the web app it is never displayed :
- the user bearer token or password;
- the group id or bearer token;

The game id is displayed on purpose because we tought it made sense for a group game to have a name and id like boardgame atlas games do. 

Since we decided to have a separate index for user and groups, everytime a change to a group or game is done, we have to check if the given entity matches the received bearer token first by getting it from elastic.