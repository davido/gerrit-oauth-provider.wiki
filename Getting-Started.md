## Installation

To build the plugin against 2.10 API, branch `stable-2.10` must be used. See [build.md](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/build.md) for build instructions.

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
[Applications settings in your GitHub account](https://github.com/settings/applications):

- Select "Register new application" and enter information about the
  application.

  Note that it is important that authorization callback URL points to
  `<canonical-web-uri-of-gerrit>/oauth`.

  ![Register new application on GitHub](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/github-1.png)
  

After application is registered, the page will show generated client id and
secret.

![Generated client id and secret](https://github.com/davido/gerrit-oauth-provider/blob/master/src/main/resources/Documentation/images/github-2.png)

### Office365

> Support was added in plugin v2.14.6.1

To obtain client-id and client-secret for Office365 OAuth, go to
[Application Registration Portal on Microsoft](https://apps.dev.microsoft.com/):

- Go to 'Add an app'

- Select your app name

- Generate a new password

- Use 'Application Id' as client-id and the password as client-secret

- Click on 'Add Platform' > 'Web'

- Select 'Allow implicit flow'

- In 'Redirect URLs', 'Add URL' `<canonical-web-uri-of-gerrit>/oauth`

