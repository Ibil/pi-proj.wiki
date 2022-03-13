
# Intro

Manage users, groups and games while using game information from boardgameatlas ( https://www.boardgameatlas.com/api/docs/search & https://api.boardgameatlas.com/api )

# [1 - Requirements, running and testing](https://github.com/isel-leic-pi/web-app-project-5/wiki/1---Requirements,-running-and-tests)

# [2 - Application Structure](https://github.com/isel-leic-pi/web-app-project-5/wiki/2---Application-Structure)

# [3 - Data Storage Design](https://github.com/isel-leic-pi/web-app-project-5/wiki/3---Data-Storage-Design)


# Remarks

You can create a new user via the api just with a bearer token or via the app with a username and password.
Users created via the api cannot be used by the app because they have no associated username and password.

The authentication with passport is used by serializing the bearer token instead of the user name because that way we can directly use it in the middleware in order to make other api requests while navigating.
The api route "/user/signin/:userName" is used to return the bearer token from the username and password when signing in

When creating or editing a game or group, it's name/id must be filled in. In these scenarios as well as any other app route, in case of failure, the index page will be rendered to the user with the correspondent error message.

For the case of changing a group name or description or deleteing the group, if there is an error, since that change is done in the FE, the user will remain in the same page while the alert message should be now visible.

The getGameDetails feature can be acessed at the app by searching for a game by name, and then clicking on the game entry row name