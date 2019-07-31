The content here came from [this](https://github.com/pferate/meetup-api/pull/17) thread, with a question asked by [denis-erashov](https://github.com/denis-erashov).

His screenshot:

![denis-erashov's screenshot](https://user-images.githubusercontent.com/52032187/62133896-4ae21c80-b2e8-11e9-880b-903507f39ce6.png)

The "Key" underlined in the screenshot is not the OAuth token -- that's actually the [client_id](https://www.oauth.com/oauth2-servers/client-registration/client-id-secret/) of the "[OAuth Consumer](https://secure.meetup.com/meetup_api/oauth_consumers/)" created on Meetup.

You will need to follow the OAuth spec protocol to authenticate and get a token. Meetup has provided a bit of info [here](https://www.meetup.com/meetup_api/auth/#oauth2). I use [Requests-OAuthlib](https://requests-oauthlib.readthedocs.io/en/latest/index.html) for the authentication. The workflow for OAuth 2 is shown [here](https://requests-oauthlib.readthedocs.io/en/latest/oauth2_workflow.html), where I use the "[Web Application Flow](https://requests-oauthlib.readthedocs.io/en/latest/oauth2_workflow.html#web-application-flow)" for my purpose.

You will need to have a server to host the redirect URI, where an authenticated client will send the response to, so you need to actually own and host the URI to capture that response. (Or I guess the redirect URI can send the user to a non-existent server, but the user will then need to manually tell you what the full URI is, as it contains the authorization code that you need, in order to request for the actual token from Meetup!)

Please see some simple sample code below.

```python
from requests_oauthlib import OAuth2Session

client_id = r'this_is_the_underlined_Key_from_your_screenshot'
client_secret = r'this_is_the_Secret_that_is_hidden_in_your_screenshot'
redirect_uri = r'https://youNeedToOwnAndHostThisServer.com/callback'
scopes = ['rsvp', 'ageless'] # if you need further scope; see Meetup docs
oauth = OAuth2Session(client_id, redirect_uri=redirect_uri, scope=scopes)
authorization_url, state = oauth.authorization_url('https://secure.meetup.com/oauth2/authorize')
print(authorization_url)

# Then, the user will need to visit the authorization_url, login with Meetup account details, to authorize access.
# This will then redirect the user to redirect_uri appended with the authorization code given by Meetup.
# In the example above, the redirect URI might look something like:
# https://youNeedToOwnAndHostThisServer.com/callback?code=abcdefg&state=xyzxyz

code = r'abcdefg' # this is the authorization code in the full redirect URI (see example above)
token_url = r'https://secure.meetup.com/oauth2/access'
# the following is to use the authorization code (single-use only) to request for the token from Meetup server
token = oauth.fetch_token(token_url, client_secret=client_secret, code=code, include_client_id=True)
# If successful, token will now contain the actual token code (in json format), within the access_token field.

# the following is just to test the API, as oauth is now authenticated.
r = oauth.get(r'https://api.meetup.com/self/groups?&sign=true&photo-host=secure&page=20')
# r should return a successful 200 response, with the correct content, i.e. listing the groups that the user is in.
```