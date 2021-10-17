1. **What is Google-4-TbSync?**
   * Google-4-TbSync is a software used to synchronize your Google addressbook(s) with your local Thunderbird installation.
   * Google-4-TbSync does _not_ provide calendar synchronization.
2. **Is Google-4-TbSync the same as, or a replacement for, TbSync?**
   * Google-4-TbSync is an add-on to TbSync, which in its turn is an add-on to Thunderbird. This means you will have to install Thunderbird + TbSync + Google-4-TbSync.
3. **Do we need another Google synchronization add-on?**
   * Short answer: yes.
   * Long answer [here](https://github.com/zanonmark/Google-4-TbSync/wiki/Why-another-Google-synchronization-add-on).
4. **Why do I need to create my own Google API Console project credentials? Can't they be stored into Google-4-TbSync like other applications do?**
   * You have to create them by yourself because Google-4-TbSync is an open source project, and "_Google forbids open source projects to include such credentials (because they would be in clear)_".
5. **How can I create my own Google API Console project credentials?**
   * Answer [here](https://github.com/zanonmark/Google-4-TbSync/wiki/How-to-generate-your-own-Google-API-Console-project-credentials).
6. **Where can I find the meaning for all the options?**
   * Answer [here](https://github.com/zanonmark/Google-4-TbSync/wiki/Account-options).
7. **I receive a "_403: access_denied_" error. What could it be?**
   * Most probably you forgot to authorize yourself when creating the Google credentials. In other words, when following [this guide](https://github.com/zanonmark/Google-4-TbSync/wiki/How-to-generate-your-own-Google-API-Console-project-credentials), add yourself at step "3 > Test users".
