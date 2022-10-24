## Why this is necessary ###

In order to use this Thunderbird add-on, a Google API Console project is needed, and specifically its _Client ID_ and _Client Secret_ properties.

As [Google forbids open source projects to include such credentials (because they would be in clear)](https://developers.google.com/terms#b_confidential_matters), **every user must create a Google API Console project on his own before using this add-on**.

## Basic steps ###

(The following steps and screenshots were valid as of May 5th 2021.)

1. Login to [Google API Console](https://console.developers.google.com).
2. In the _Dashboard_ page, create a new project with:
   * _Project name_: whatever you want, e.g.: "YOURNAME-Google-4-TbSync".
     ![](images/google-api-console-project-credentials-2.1.png)
     ![](images/google-api-console-project-credentials-2.2.png)
3. In the _OAuth consent screen_ page, create a new consent screen with:
   * _User type_: external;
     ![](images/google-api-console-project-credentials-3.1.png)
   * _App name_: whatever you prefer, but it would be appropriate to reuse the project name, e.g.: "YOURNAME-Google-4-TbSync";
   * _User support email_: your email address;
     ![](images/google-api-console-project-credentials-3.2.1.png)
   * _Developer contact information_: your email address;
     ![](images/google-api-console-project-credentials-3.2.2.png)
   * scopes: "https://www.googleapis.com/auth/userinfo.profile", "https://www.googleapis.com/auth/userinfo.email" (which will be displayed in _Your non-sensitive scopes_) and "https://www.googleapis.com/auth/contacts" (which will be displayed in _Your sensitive scopes_);
     ![](images/google-api-console-project-credentials-3.3.1.png)
     ![](images/google-api-console-project-credentials-3.3.2.png)
     ![](images/google-api-console-project-credentials-3.3.3.png)
     ![](images/google-api-console-project-credentials-3.3.4.png)
   * _Test users_: your email address (just to test that everything works fine) and all the email addresses you want to use this add-on (i.e.: all the Google accounts you want to synchronize with).
     ![](images/google-api-console-project-credentials-3.4.1.png)
     ![](images/google-api-console-project-credentials-3.4.2.png)
     ![](images/google-api-console-project-credentials-3.4.3.png)
4. In the _Credentials_ page, create a OAuth Client ID with:
   * _Application type_: Desktop app;
   * _Name_: whatever you want.
     ![](images/google-api-console-project-credentials-4.1.png)
     ![](images/google-api-console-project-credentials-4.2.png)
   Write down the Client ID and Client Secret properties displayed on screen (and **keep them safe!**).
5. In the _Library_ page, search for the _Google People API_ card and enable the corresponding API.
   ![](images/google-api-console-project-credentials-5.1.png)
   ![](images/google-api-console-project-credentials-5.2.png)
   Also make sure the _Contacts API_ is _not_ enabled, as it would interfere with _Google People API_.

You're done. **Store those credentials properly!**
