## Why this is necessary ###

In order to use this Thunderbird add-on, a Google Cloud Console project is needed, and specifically its _Client ID_ and _Client Secret_ properties.

As [Google apparently forbids open source projects to include such credentials (because they would be in clear)](https://developers.google.com/terms#b_confidential_matters), **every user must create a Google Cloud Console project on his own before using this add-on**.

## Basic steps ###

(The following steps and screenshots were valid as of October 24th 2022.)

1. Login to [Google Cloud Console](https://console.cloud.google.com).
2. In the _Enabled APIs & services_ page, create a new project with:
     ![](images/google-cloud-console-project-credentials-2.0.png)
   * _Project name_: whatever you want, e.g.: "YOURNAME-Google-4-TbSync".
     ![](images/google-cloud-console-project-credentials-2.1.png)
3. In the _Library_ page, search for the _Google People API_ card and enable the corresponding API.
   ![](images/google-cloud-console-project-credentials-3.0.1.png)
   ![](images/google-cloud-console-project-credentials-3.0.2.png)
   Also make sure the _Contacts API_ is _not_ enabled, as it would interfere with _Google People API_.
4. In the _OAuth consent screen_ page, create a new consent screen with:
   * _User type_: external;
     ![](images/google-cloud-console-project-credentials-4.1.png)
   * _App name_: whatever you prefer, but it would be appropriate to reuse the project name, e.g.: "YOURNAME-Google-4-TbSync";
   * _User support email_: your email address;
     ![](images/google-cloud-console-project-credentials-4.3.png)
   * _Developer contact information_: your email address;
     ![](images/google-cloud-console-project-credentials-4.4.png)
   * scopes: "https://www.googleapis.com/auth/userinfo.profile", "https://www.googleapis.com/auth/userinfo.email" (which will be displayed in _Your non-sensitive scopes_) and "https://www.googleapis.com/auth/contacts" (which will be displayed in _Your sensitive scopes_); just for the sake of simplicity, these are the same lines you can simply copy & paste:
     ```
     https://www.googleapis.com/auth/userinfo.profile
     https://www.googleapis.com/auth/userinfo.email
     https://www.googleapis.com/auth/contacts
     ```
     ![](images/google-cloud-console-project-credentials-4.5.1.png)
     ![](images/google-cloud-console-project-credentials-4.5.2.png)
     ![](images/google-cloud-console-project-credentials-4.5.3.png)
   * _Test users_: your email address (just to test that everything works fine) and all the email addresses you want to use this add-on (i.e.: all the Google accounts you want to synchronize with).
     ![](images/google-cloud-console-project-credentials-4.6.1.png)
     ![](images/google-cloud-console-project-credentials-4.6.2.png)
     ![](images/google-cloud-console-project-credentials-4.6.3.png)
5. In the _Credentials_ page, create a OAuth Client ID with:
   * _Application type_: Desktop app;
   * _Name_: whatever you want.
     ![](images/google-cloud-console-project-credentials-5.2.1.png)
     ![](images/google-cloud-console-project-credentials-5.2.2.png)
     ![](images/google-cloud-console-project-credentials-5.2.3.png)
   Write down the Client ID and Client Secret properties displayed on screen (and **keep them safe!**).

You're done. **Store those credentials properly!**
