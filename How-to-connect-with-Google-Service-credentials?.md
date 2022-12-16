# How to login and setup Google Cloud console?

100YearPortfolioBot uses Google Sheets to work. The file stores the settings of the bot and the bot’s status is displayed there.

To launch the bot you need:
1. Log in to your Google account;
2. Open the bot file with the [default configuration](https://docs.google.com/spreadsheets/d/1obLsSavQ6pHnJiQDTDvvBAH3imC9BksAYKd7EzLaWkk/edit#gid=0);
3. Make a copy of the bot file: **File** -> **Make a copy**.

![Make a Copy](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/MakeACopy.PNG)

![Make a Copy 2](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/MakeACopy2.PNG)

4. Configure access to the bot file: **File -> Share -> Share with others**.

![Share with others](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/ShareWithOthers.PNG)

5. In the “General access”, select **Anyone with the link** and the **Viewer** role.

![Manage Access](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/GeneralAccess.PNG)

6. Open the [Google Cloud console](https://console.cloud.google.com/) (Google account must be logged in);
7. Click **Select a project** -> **NEW PROJECT**;

![NewProjectButton](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/NewProjectButton.png)

8. Fill in the **Project name** field and click **CREATE**.
![New project](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/NewProject.png)

# How to enable Google Sheets API?

1. Select the created project;

![SelectNewProject](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/SelectNewProject.png)

2. In the **Navigation** menu, select **APIs & Services** -> **Enabled APIs & Services**;

![EnableApiNavigation](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/EnableAPINavigation.png)

3. Click **ENABLE APIS AND SERVICES**;

![EnableApiMenu](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/EnableApiMenu.png)

4. In the opened **API** library, select **Google Sheets API**;

![API store](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/ApiStore.png)

5. Click **ENABLE**;

![GoogleSheetsAPI](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/GoogleSheetsApi.png)

# How to create Google Service account?

1. Select **Credentials** -> **CREATE CREDENTIALS**;

![CreateCredentialMenu](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CreateCredentialMenu.png)

2. Select **Service account** from the list;

![CreateServiceAccount](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CreateServiceAccountMenu.png)

3. Fill in the required fields in the “Service account details” and click **CREATE AND CONTINUE**. *The fields in “Grant this service account access to project” and “Grant users access to this service account” are optional;

![CreateAccountDialog](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CreateAccountDialog.png)

4. Click **DONE**.

![CreateAccountDialog2](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CreateAccountDialog2.png)

# How to generate a Service credentials file?

1. Add a key for the generated service account by opening the created e-mail;

![NewAccountTable](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/NewAccountTable.png)

2. Go to the **KEYS** tab and in “ADD KEY” select **Create new key**;

![AddKeyMenu](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/AddKeyMenu.png)

3. Select the **JSON** key type and click **CREATE**;

![NewCredFile](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/NewCredFile.png)

4. *The private key will be generated and downloaded automatically*;

![SaveKeyFile](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/SaveKeyFile.png)

5. Copy the created e-mail to register it in the configuration file.

# How to setup Google Sheet with Service credentials?
1. Copy the created e-mail to register it in the configuration file.
![CopyServiceEmail](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CopyServiceEmail.png)

2. Go to the document with the bot settings, open the **Share** window (Share button in the upper right corner or **File -> Share-> Share with others**). Insert the e-mail, select the **Editor** rights and click **Share**;

![AddServiceSheet](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/AddServiceAccToSheet.png)

3. Copy the link to the document with the configuration.

# How to connect Service credentials to Algo bot?

1. Paste the copied link into the **SheetLink** field in the **New Bot Instance** window. 
*The **CredsFile** parameter is not required for launching the bot, in this case the status will not be written in the configuration file.

![CopySheetLink](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/CopySheetLink.png)

2. In the **CredsFile** field, select the previously automatically downloaded credentials file. 

![SetupWindowLink](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/SetupWindowWithAccLink.png)

3. Launch the bot.

![SetCredFile](https://github.com/SoftFx/AlgoBots/blob/develop/.github/screens/HowToConnectWithGoogleService/SetCredFileInSetup.png)
