## Installation

To build the plugin, Gerrit 2.10.1 release must be used. Given that plugin doesn't support standalone build mode yet, Gerrit must be cloned and build first. See the instructions and prerequisites for building Gerrit: <link>.

to build the plugin, issue the following command:

```
  $ cd <gerrit>
  $ buck build plugins/gerrit-oauth-provider
```

Binary artifact is

```
  $ ls -all plugins/gerrit-oauth-provider/gerrit-oauth-provider.jar
```

## Obtaining provider authorizations

### Google

To obtain client-id and client-secret for Google OAuth, go to
[Google Developers Console](https://console.developers.google.com):

- Create a project

  ![Create a porject](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/google-1.png)

- Go inside the created project

- In "APIs & auth"/"Credentials" select "Create new Client ID" and
create Client ID for a Web application

  ![Create Client ID for a Web application](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/google-2.png)

- Enter additional information about the project, which will be
  presented to user during the authentication process

  ![Enter additional information](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/google-3.png)

- Specify authorized redirect URL: `<canonical-web-uri-of-gerrit>/oauth`

  ![Specify authorized redirect URI](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/google-4.png)

After the final step, the page will show generated client id and
secret.

![Generated id and secret](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/google-5.png)

### GitHub

To obtain client-id and client-secret for GitHub OAuth, go to
[Applications settings in your GitHub account](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/https://github.com/settings/applications):

- Select "Register new application" and enter information about the
  application.

  Note that it is important that authorization callback URL points to
  `<canonical-web-uri-of-gerrit>/oauth`.

  ![Register new application on GitHub](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/github-1.png)
  

After application is registered, the page will show generated client id and
secret.

![Generated client id and secret](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/github-2.png)


