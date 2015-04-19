Q. What is the difference between authentication type OAUTH and OpenID?

A. When you start from scratch then you probably want OAUTH. When you've used `non-SSO OpenID` and need Google OAuth provider support after OpenID service shutdown, then you need Hybrid OpenID+OAuth authentication method. This is supported with auth.type = 'OpenID'.

Q. Why linking of user identity from old Google's OpenID account to new OAuth provider doesn't work for my site?

A. It works. Verify that you'have configured the plugin correctly:

```
  [plugin "gerrit-oauth-provider-google-oauth"]
  [...]
    link-to-existing-openid-accounts = true
```

and that your domain remained the same as it was used with OpenID. Check the discussion in this issue: [Issue #2](https://github.com/davido/gerrit-oauth-provider/issues/2).

Q. Why linking of user identities doesn't work from the UI?

A. This [late feature](https://github.com/davido/gerrit-oauth-provider/issues/12) wasn't merged yet:

* https://gerrit-review.googlesource.com/67280
* https://gerrit-review.googlesource.com/67281

Q. Why switching of user accounts doesn't work from the UI?

A. This [late feature](https://github.com/davido/gerrit-oauth-provider/issues/11) wasn't merged yet:

* https://gerrit-review.googlesource.com/67282

Q. Why I am getting [identity is untrusted](https://github.com/davido/gerrit-oauth-provider/issues/4) error with Hybrid OpenID+OAuth method?

A. You need to set `trustedOpenID`:

```
  [oauth]
    trustedOpenID=^.*$
```

Q. How to configure the proxy with this plugin?

A. Check this [Proxy support request](https://github.com/davido/gerrit-oauth-provider/issues/24).
