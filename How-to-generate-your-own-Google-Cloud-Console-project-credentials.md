## Why this is necessary ###

In order to use this Thunderbird add-on, a Google Cloud Console project is needed, and specifically its _Client ID_ and _Client Secret_ properties.

As [Google apparently forbids open source projects to include such credentials (because they would be in clear)](https://developers.google.com/terms#b_confidential_matters), **every user must create a Google Cloud Console project on his own before using this add-on**.

## Basic steps ###

(Please note: the following steps and screenshots were valid as of October 4th 2025.)

1. Login to [Google Cloud Console](https://console.cloud.google.com).
2. In the _APIs and services > Enabled APIs and services_ page:
   * Create a new project.
     ![](images/google-cloud-console-project-credentials-2.1.png)
     (From now on, you will be using this project and applying all the subsequent commands to it.)
   * Configure:
     * _Project name_: whatever you want, e.g.: "YOURNAME-Google-4-TbSync":
       ![](images/google-cloud-console-project-credentials-2.2.png)
3. In the _APIs and services > Library_ page:
   * Search for the _Google People API_ card and enable the corresponding API.
     ![](images/google-cloud-console-project-credentials-3.1.png)
     ![](images/google-cloud-console-project-credentials-3.2.png)
     Also make sure the _Contacts API_ is _not_ enabled, as it would interfere with _Google People API_.
4. In the _OAuth consent screen_ page:
   * Create a new consent screen.
     ![](images/google-cloud-console-project-credentials-4.1.png)
   * Configure:
     * _App name_: whatever you prefer, but it would be appropriate to reuse the project name, e.g.: "YOURNAME-Google-4-TbSync";
     * _User support email_: your email address;
       ![](images/google-cloud-console-project-credentials-4.2.png)
     * _Audience_: external;
       ![](images/google-cloud-console-project-credentials-4.3.png)
     * _Contact information_: your email address;
       ![](images/google-cloud-console-project-credentials-4.4.png)
     * _I agree to the Google API services user data policy_ checked.
       ![](images/google-cloud-console-project-credentials-4.5.png)
   * Confirm by clicking the _Create_ button.
     ![](images/google-cloud-console-project-credentials-4.6.png)
5. In the _Google Auth Platform > Audience_ page:
   * Configure:
     * _Test users_: your email address (just to test that everything works fine) and all the email addresses you want to use this add-on (i.e.: all the Google accounts you want to synchronize with).
       ![](images/google-cloud-console-project-credentials-5.1.png)
       ![](images/google-cloud-console-project-credentials-5.2.png)
       ![](images/google-cloud-console-project-credentials-5.3.png)
6. In the _Google Auth Platform > Clients_ page:
   * Create a new OAuth Client ID.
     ![](images/google-cloud-console-project-credentials-6.1.png)
   * Configure:
     * _Application type_: Desktop app;
     * _Name_: whatever you want (it can be appropriate to reuse the project name, e.g.: "YOURNAME-Google-4-TbSync").
       ![](images/google-cloud-console-project-credentials-6.2.png)
   * Write down the Client ID and Client Secret properties displayed on screen (and **keep them safe!**). **You will not be able to download the Client Secret again!**
     ![](images/google-cloud-console-project-credentials-6.3.png)
7. In the _Google Auth Platform > Data access_ page:
   * Configure:
     * scopes: "https://www.googleapis.com/auth/userinfo.profile", "https://www.googleapis.com/auth/userinfo.email" (which will be displayed in _Your non-sensitive scopes_) and "https://www.googleapis.com/auth/contacts" (which will be displayed in _Your sensitive scopes_); just for the sake of simplicity, these are the same lines you can simply copy & paste:
       ```
       https://www.googleapis.com/auth/userinfo.profile
       https://www.googleapis.com/auth/userinfo.email
       https://www.googleapis.com/auth/contacts
       ```
       ![](images/google-cloud-console-project-credentials-7.1.png)
       ![](images/google-cloud-console-project-credentials-7.2.png)
       ![](images/google-cloud-console-project-credentials-7.3.png)

You're done. **Store the credentials properly!**
