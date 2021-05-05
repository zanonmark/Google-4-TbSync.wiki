### Why this is necessary ###

In order to use this Thunderbird add-on, a Google API Console project is needed, and specifically its _Client ID_ and _Client Secret_ properties.

As Google forbids open source projects to include such credentials (because they would be in clear), **every user must create a Google API Console project on his own before using this add-on**.

### Basic steps ###

1. Login to [Google API Console](https://console.developers.google.com).
2. From the _Dashboard_ page, create a new project with:
   * _Project name_: whatever you want, e.g.: "YOURNAME-Google-4-TbSync".
     ![](images/google-api-console-project-credentials-2.1.png)
     ![](images/google-api-console-project-credentials-2.2.png)
3. In the _Credentials_ page, create a OAuth Client ID with:
   * _Application type_: Desktop app;
   * _Name_: whatever you want.
4. Write down the Client ID and Client Secret properties displayed on screen (and **keep them safe!**).
5. In the _OAuth consent screen_ page, create a new consent screen with:
   * _User type_: external;
   * _App name_: whatever you want, but it would be appropriate to reuse the project name, e.g.: "YOURNAME-Google-4-TbSync";
   * _User support email_: your email address;
   * _Developer contact information_: your email address;
   * scopes: "https://www.googleapis.com/auth/userinfo.profile", "https://www.googleapis.com/auth/userinfo.email" (which will be displayed in _Your non-sensitive scopes_) and "https://www.googleapis.com/auth/contacts" (which will be displayed in _Your sensitive scopes_);
   * _Test users_: your email address (just to test that everything works fine) and all other email addresses you want to use this add-on.
6. In the _Library_ page, search for the _Google People API_ card and enable the corresponding API.

**Store those credentials properly!**
