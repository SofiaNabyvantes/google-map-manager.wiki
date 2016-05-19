##Search API on Social Networks
###Facebook 
####Facebook Access Token
Facebook Graph Search API calls must be signed with an access token.
 
Access tokens on the web often have a lifetime of about one hour, but will automatically be refreshed when required. 
If you want to use access tokens for longer-lived web apps, especially server side, you need to generate a long-lived token. **A long-lived token generally lasts about 60 days**

In our project, we use long-lived access token and this token we must regenerate when time expires. The last time the token was generated on May 17, 2016

Use the next step to regenerate access token:

1. generate short-lived access token on the <a href="https://developers.facebook.com/tools/explorer">Graph API Explorer</a> choose your application and click on the **Get Access Token**.

2. generate long-lived access token on <a href="https://developers.facebook.com/tools/debug/accesstoken/">Access Token Debugger</a>  tool  click on the **Extend Access Token**.

Facebook's official SDKs manage the lifetime of tokens When using the SDK will handle making sure that tokens are refreshed before they expire.