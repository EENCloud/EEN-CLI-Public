# Introduction

## Latest CLI Version

The latest CLI release version: ![Latest Release](https://img.shields.io/github/v/release/EENCloud/EEN-CLI-Public)

## Using the CLI

## Setting-up of Executable File

- Extraction of file from a compressed file format

  #### **In Linux:**

  - There are multiple ways to extract a file from a compressed file. Here are the step-by-step instructions:

  - First method:

    1. Point the cursor on the compressed file.
    2. Right-click on it to trigger the context-menu (right-click menu).
    3. On the context menu select the `Extract Here` option to extract the file in the same directory or
       Select the `Extract to` option in order to extract the file into the current directory or directory of your choice.

  - Second method:

    1. Point the cursor on the compressed file.
    2. Left-Double-click on it to trigger a window that shows the extraction option.
    3. Select the `Extract` button to extract the file into the desired directory.

  - Third method:
    1. Open the terminal in the directory where the compressed file is stored.
    2. Type in the terminal command `unzip brivo.zip` to extract the file in the current directory.
    ```
    unzip brivo.zip
    ```

  #### **In Windows:**

  - Here are the step-by-step instructions:
    1. Point the cursor on the compressed file.
    2. Right-click on it to trigger context-menu(right-click menu).
    3. On the context menu select `Extract All`.
    4. A window is triggered that shows an input box which is used to insert the directory path to a chosen directory.
    5. After choosing a directory click on the `Extract` button, to extract the file to the chosen directory.

<br/>

#### Notes:

- For all commands with `--prompt` option will show user confirmation prompts. This means it will show confirmation message when overwriting any existing files.
- Open all the CSV file outputs in Google Sheets or Libre Office as Excel has formatting issues.
- `verbose mode` : Use `--verbose` along with the commands to access the verbose mode.
- All time inputs should be of the format `YYYYMMDDhhmmss.sss (20230125062511.000)`
- Execute this extracted file by mapping up the directory path of the brivo on the terminal
- Each command should start with `./`.

  Examples:

  ```
  brivo --version
  ```

- To check if the executable works fine

  - Run the command:

  ```
   brivo video
  ```

  - Output:

  ```
  v<version number>

    usage: brivo video [-v | --version] [-h | --help] <object> <command> [<args>]

    These are common brivo video commands used in various situations:

    auth login              login to the account
    auth logout             logout of the account

    camera list             list all cameras
    camera status           list status of all cameras

    bridge list             list all bridges
    bridge availability     get bridge availability

    'brivo video help' lists all the commands and options
    'brivo video <command> help' lists the usage with options and descriptions
  ```

# Brivo Video CLI Manual

## NAME

`brivo video` - A command-line tool for managing and retrieving information related to cameras, bridges, users, and more in a cloud-based environment.

## SYNOPSIS

```
brivo video [OPTIONS] <object> <command> [ARGS]
```

## DESCRIPTION

The **brivo video** CLI provides various commands to interact with cameras, bridges, users, sites, and other resources. It offers multiple options for fetching information in different formats (CSV, tree structure, etc.) and supports both standard and v1 APIs.

#### Options:

- **--help, -h**
  Displays the help information for the brivo video command or a specific object.

- **--version**
  Displays the current version of the brivo video CLI.

## COMMANDS

### Version

```
brivo --version
```

Displays the version of the brivo video CLI.

### Help

```
brivo help
```

Shows detailed help instructions. For shorter help on a specific object, use:

```
brivo video <object> --help
```

## General Options:

General options are available for all commands that include `[general-options]` in their usage.

- `--call-time`
  Display api response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display how to execute the selected subcommand and provides usage examples.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

Note: `--prompt` may be unavailable for some commands.

## EXAMPLES

```
brivo help
brivo --help
brivo -h
brivo auth --help
brivo video camera list --help

```

### Time

Shows the execution time of the command, use:

```
brivo video <object> [COMMAND] [options] --time
```

### Call Time

Shows the time taken to get response from api, use:

```
brivo video <object> [COMMAND] [options] --call-time
```

# auth

## NAME

`auth` - authentication commands for Eagle Eye video and Brivo access control

## SYNOPSIS

```
brivo auth [COMMAND] [options]
```

## DESCRIPTION

The **brivo auth** command provides utilities for logging in and out of Eagle Eye video and Brivo access control. By default, `auth login` and `auth logout` operate on both services. Use `-v/--video` or `-a/--access` to target a single service.

When logging in, the user is redirected to a login URL and completes authentication in the web browser. The `--v1` option authenticates directly through the CLI using username and password (Eagle Eye video only). Note: The `--v1` option is deprecated.

## COMMANDS

### login

Log in to Eagle Eye video, Brivo access control, or both.

#### Usage:

```
brivo auth login [options] [general options]
```

#### Options:

- `-v, --video`
  Login only to Eagle Eye video.
- `-a, --access`
  Login only to access control.
- `-p, --password <password>`
  Password for login (Eagle Eye video only). Use quotes around the password if it contains special characters (e.g., `--password "MyP@ssw0rd!"`).
- `-u, --username <username>`
  Username for login (Eagle Eye video only, e.g., `--username admin@example.com`).
- `--v1`
  Use v1 api (Eagle Eye video only). Requires `--username` and `--password` (deprecated).

#### Notes:

- `--password`, `--username` and `--v1` are Eagle Eye video-only options and cannot be combined with `--access`.
- Without any flag, login is attempted for both Eagle Eye video and access control.

#### EXAMPLES

- Login to both Eagle Eye video and access control (browser-based):

```bash
brivo auth login
```

- Login to Eagle Eye video only (browser-based):

```bash
brivo auth login --video
```

- Login to Eagle Eye video using v1 API:

```bash
brivo auth login --video --v1 --username johndoe --password secret
```

- Login to access control only (browser-based):

```bash
brivo auth login --access
```

---

### logout

Log out of Eagle Eye video, Brivo access control, or both.

#### Usage:

```
brivo auth logout [options] [general options]
```

#### Options:

- `-v, --video`
  Logout only from Eagle Eye video.
- `-a, --access`
  Logout only from access control.

#### Notes:

- Without any flag, logout is attempted for all logged-in services. No error is shown if one service is not logged in - only if both are not logged in.
- `--video` and `--access` cannot be combined.

#### EXAMPLES

- Logout from both services:

```bash
brivo auth logout
```

- Logout from Eagle Eye video only:

```bash
brivo auth logout --video
```

- Logout from access control only:

```bash
brivo auth logout --access
```

---

### list

List all logged-in users across Eagle Eye video and Brivo access control. At least one service must be logged in.

#### Usage:

```
brivo auth list [options] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: account-id, user-id, account-name, user-name, account-type, platform).
- `-l, --long`
  Display full details including account ID, user ID, account name, user name, account type, and platform.

#### EXAMPLES

- List all logged-in users:

```bash
brivo auth list
```

- List with column headers:

```bash
brivo auth list --header
```

- List with full details:

```bash
brivo auth list --long
```

#### Output

Short format:

```text
Account
Jibi Joseph(ca08135f) [video]
Jibi Joseph(10145329) [access]
```

Long format (`-l`):

```text
Account Id    User Id    Account Name          User Name     Account Type    Platform
ca08135f      ...        My EEN Account        Jibi Joseph   reseller        video
10145329      ...        Brivo CLI Testing     Jibi Joseph   -               access
```

---

### switch

Switch to a different logged-in user. Use `-v/--video` for Eagle Eye video accounts or `-a/--access` for Brivo access control (one of them is required). To switch into a sub-account, use `brivo video account switch`.

#### Usage:

```
brivo auth switch [options] [general options]
```

#### Options:

- `-v, --video`
  Switch Eagle Eye video user.
- `-a, --access`
  Switch Brivo access control user.
- `--user-id [user id]`
  Specify the user ID to switch to.
- `--username [username]`
  Specify the username to switch to.

#### EXAMPLES

- Switch Eagle Eye video user by user ID:

```bash
brivo auth switch --video --user-id <user ID>
```

- Switch Eagle Eye video user by username:

```bash
brivo auth switch --video --username johndoe@example.com
```

- Switch Brivo access control user:

```bash
brivo auth switch --access --user-id <user ID>
```

#### Notes:

- Exactly one of `--video` or `--access` must be provided. They cannot be used together.
- Either `--user-id` or `--username` must be provided.
- To switch into a reseller sub-account, use `brivo video account switch` instead.

---

# user - Manage Users

## NAME

`user` - manage and interact with users.

## SYNOPSIS

```
brivo video user [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `user` command allows you to manage users, list user permissions, and export user data in various formats.

## COMMANDS

### list

List users.

#### Usage:

```
brivo video user list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate a chart in an HTML file.
- `--include [value1, value2]`
  Display associated items (supported values: email, firstname, id, lastname, permission, status).
- `-l, --long`
  Display details of user including language, last login, login status, permissions, and either accessible cameras (end user accounts) or accessible accounts (reseller accounts).

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--firstname [first-name1, first-name2]`
  Filter by first name.
- `--id [id1, id2]`
  Filter by user ID.
- `--lastname [last-name1, last-name2]`
  Filter by last name.
- `--status [status1, status2]`
  Filter by status (supported values: active, pending, blocked).

#### Actions:

- If `--html` is specified, generate a user permissions report.
- If `--csv` is specified, export users in CSV format.
- If `--json` is specified, export users in JSON format.
- If `--google-sheet` is specified, export and upload user data to Google Sheets.

## EXAMPLES

- To list all users:

```bash
brivo video user list --header --csv
```

#### Output

```csv
"id","account id","first name","last name"
"ca046095","00052029","Anandhakrishnan","M"
"ca01060e","00052029","Anandhan","Sreekumar"
```

- To list users in CSV format:

```bash
brivo video user list --csv -f users.csv
```

- To generate an HTML report of user permissions:

```bash
brivo video user list --html
```

- To list all users with full details (reseller account):

```bash
brivo video user list --long --header
```

#### Output (reseller)

```csv
"id","account id","first name","last name","e-mail","accounts","language","last login","login status","permissions"
"ca046095","00052029","John","Doe","john@example.com","Acme Corp [00195229], Widget Co [00195230]","en","2024-01-15T10:00:00Z","active","administrator"
```

> **Note:** For reseller accounts, the `--long` flag shows an **Accounts** column listing all sub-accounts each user can access in `account_name [account_id]` format. For end user accounts, it shows an **Accessible Cameras** column instead.

---

### add

Add a new user to the account.

#### Usage:

```
brivo video user add [options] [general options]
```

#### Required Options:

- `--email [email]`
  Specify email id of the user.
- `--first-name [first-name]`
  Specify first name of the user.
- `--last-name [last-name]`
  Specify last name of the user.

#### Options:

- `--grant-all-accounts`
  Grant access to all accounts.
- `--grant-all-cameras`
  Grant access to all cameras.
- `--grant-all-layouts`
  Grant access to all layouts.
- `--grant-all-locations`
  Grant access to all locations.
- `--grant-all-multicameras`
  Grant access to all multi cameras.
- `--grant-all-speakers`
  Grant access to all speakers.
- `--permissions [permission1, permission2]`
  Specify permissions (supported values: viewVSP, editMap, talkDown, editUsers, controlPTZ, editSharing, exportUsers, viewArchive, editArchive, viewVSPRule, editVSPRule, editAccounts, viewAuditLog, editSpeakers, viewLiveVideo, administrator, createLayouts, downloadVideo, upgradeEdition, addEditSpeakers, viewVehicleList, editVehicleList, viewAutomations, editAutomations, editPTZStations, editMotionAreas, viewPreviewVideo, turnCamerasOnOff, viewHistoricVideo, layoutAdministrator, editAllCameraSettings, addEditBridgesCameras, editNoBillingDeviceSettings, viewInvoice, addRemovePayment, placeOrders, viewShipments, editResellerUsers, editAdminUsers, viewPricingInformation, viewResellerProgramInformation).
- `--role-id [id1, id2]`
  Specify role ids.

#### EXAMPLES

- To add a user with first name 'addcli', last name 'test', email 'addcli@gmail.com' with permissions 'viewVSP, addEditBridgesCameras, viewAuditLog', with access to all cameras:

```bash
brivo video user add --first-name 'addcli' --last-name 'test' --email 'addcli@gmail.com' --permissions 'viewVSP, addEditBridgesCameras, viewAuditLog' --grant-all-cameras
```

#### Output

**Successful Output Example:**

```text
successfully added user: (id: ca03cfda)
```

**Error Output Example:**

```text
error: unable to add user: the resource already exists (status: 409)
```

---

### delete

Delete a user from the account.

#### Usage:

```
brivo video user delete [options] [general options]
```

#### Options:

- `--email [email]`
  Specify email of the user to delete.
- `--id [id]`
  Specify id of the user to delete.

#### EXAMPLES

- To delete a user with id '1234':

```bash
brivo video user delete --id ca03cfda
```

#### Output

**Successful Output Example:**

```text
successfully deleted the user: John Doe (john.doe@example.com) (ca03cfda)
```

**Error Output Example:**

```text
error: unable to delete user from the account: the resource was not found (status: 404)
```

#### Notes

- Either --email or --id option must be provided.

---

### set

Update user settings.

#### Usage:

```
brivo video user set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `account`
  Grant or revoke user access to sub-accounts (reseller accounts only).
- `firstname <first-name>`
  Update first name.
- `lastname <last-name>`
  Update last name.
- `permission <permissions>`
  Update permission.
- `status`
  Enable or disable a user.

---

### set firstname

Update the first name of users.

#### Usage:

```
brivo video user set firstname <first-name> [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--id [id1, id2]`
  Filter by user ID. Use `*` to target all users.

#### Example:

```bash
brivo video user set firstname "John" --email "user@example.com"
```

#### Output

**Successful Output Example:**

```
updated settings for 2/2 users

"user id","user email","user name","is successful"
"ca020825","alice@example.com","Alice Johnson","yes"
"ca04fb15","bob@example.com","Bob Doe","yes"
```

**Error Output Example:**

```
updated settings for 1/2 users

"user id","user email","user name","is successful","error reason"
"ca020825","alice@example.com","Alice Johnson","yes",""
"ca04fb15","bob@example.com","Bob Doe","no","the resource was not found (response status: 404)"
```

---

### set lastname

Update the last name of users.

#### Usage:

```
brivo video user set lastname <last-name> [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--id [id1, id2]`
  Filter by user ID. Use `*` to target all users.

#### Example:

```bash
brivo video user set lastname "J" --email "user@example.com"
```

#### Output

**Successful Output Example:**

```
updated settings for 2/2 users

"user id","user email","user name","is successful"
"ca020825","alice@example.com","Alice Johnson","yes"
"ca04fb15","bob@example.com","Bob Doe","yes"
```

**Error Output Example:**

```
updated settings for 1/2 users

"user id","user email","user name","is successful","error reason"
"ca020825","alice@example.com","Alice Johnson","yes",""
"ca04fb15","bob@example.com","Bob Doe","no","the resource was not found (response status: 404)"
```

---

### set status

Activate or block users.

#### Usage:

```
brivo video user set status [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `--disable`
  Disable user
- `--enable`
  Enable user
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--id [id1, id2]`
  Filter by user ID. Use `*` to target all users.

#### Examples:

- To enable users by ID:

  ```bash
  brivo video user set status --enable --id 'ca020825, ca04fb15' --header
  ```

- To disable all users:

  ```bash
  brivo video user set status --disable --id '*' --header
  ```

#### Output

**Successful Output Example:**

```
updated settings for 2/2 users

"user id","user email","user name","is successful"
"ca020825","alice@example.com","Alice Johnson","yes"
"ca04fb15","bob@example.com","Bob Doe","yes"
```

**Error Output Example:**

```
updated settings for 1/2 users

"user id","user email","user name","is successful","error reason"
"ca020825","alice@example.com","Alice Johnson","yes",""
"ca04fb15","bob@example.com","Bob Doe","no","the resource was not found (response status: 404)"
```

---

### set permission

Update user permissions.

#### Usage:

```
brivo video user set permission <permissions> [options] [selectors] [general options]
```

#### Arguments:

- `permissions` — supported values:
  `viewVSP`, `editMap`, `talkDown`, `editUsers`, `controlPTZ`, `editSharing`, `exportUsers`, `viewArchive`, `editArchive`, `viewVSPRule`, `editVSPRule`, `editAccounts`, `viewAuditLog`,
  `editSpeakers`, `viewLiveVideo`, `administrator`, `createLayouts`, `downloadVideo`, `upgradeEdition`, `addEditSpeakers`, `viewVehicleList`, `editVehicleList`, `viewAutomations`,
  `editAutomations`, `editPTZStations`, `editMotionAreas`, `viewPreviewVideo`, `turnCamerasOnOff`, `viewHistoricVideo`, `layoutAdministrator`, `editAllCameraSettings`,
  `addEditBridgesCameras`, `editNoBillingDeviceSettings`, `viewInvoice`, `addRemovePayment`, `placeOrders`, `viewShipments`, `editResellerUsers`, `editAdminUsers`,
  `viewPricingInformation`, `viewResellerProgramInformation`.

> **Note:** The following permissions are only available for reseller accounts: `viewShipments`, `editResellerUsers`, `editAdminUsers`, `viewPricingInformation`, `viewResellerProgramInformation`. Setting these on an end user account will result in an error.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `--disable`
  Disable permission.
- `--enable`
  Enable permission.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--id [id1, id2]`
  Filter by user ID. Use `*` to target all users.

#### Examples:

- To enable permissions for users by ID:

  ```bash
  brivo video user set permission 'editMap,viewVSP' --enable --id 'ca020825, ca04fb15' --header
  ```

- To disable a permission for all users:

  ```bash
  brivo video user set permission 'viewVSP' --disable --id '*' --header
  ```

#### Output

**Successful Output Example:**

```
updated settings for 2/2 users

"user id","user email","user name","is successful"
"ca020825","alice@example.com","Alice Johnson","yes"
"ca04fb15","bob@example.com","Bob Doe","yes"
```

**Error Output Example:**

```
updated settings for 1/2 users

"user id","user email","user name","is successful","error reason"
"ca020825","alice@example.com","Alice Johnson","yes",""
"ca04fb15","bob@example.com","Bob Doe","no","the resource was not found (response status: 404)"
```

---

### set account

Grant or revoke user access to accounts (reseller accounts only).

#### Usage:

```
brivo video user set account [options] [selectors] [general options]
```

#### Options:

- `--account-id [id1, id2]`
  Specify account IDs to grant or revoke access to.
- `--account-name [name1, name2]`
  Specify account names to grant or revoke access to (exact match, case-insensitive).
- `--csv`
  Display details in CSV format.
- `--grant`
  Grant user access to specified accounts.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--revoke`
  Revoke user access from specified accounts.

#### Selectors:

- `--email [email-id1, email-id2]`
  Filter by email ID.
- `--id [id1, id2]`
  Filter by user ID. Use `*` to target all users.

#### Notes:

- Either `--grant` or `--revoke` must be specified, but not both.
- Either `--account-id` or `--account-name` must be specified, but not both.
- Either `--id` or `--email` must be specified. Use `--id '*'` to target all users.
- When using `--account-name`, an error is returned if multiple accounts share the same name — use `--account-id` instead.

#### Examples:

- To grant a user access to an account by account ID:

  ```bash
  brivo video user set account --grant --account-id 00195229 --id ca01b011
  ```

- To revoke access from all users for a specific account:

  ```bash
  brivo video user set account --revoke --account-id 00195229 --id '*'
  ```

- To grant access by account name:

  ```bash
  brivo video user set account --grant --account-name "Acme Corp" --email user@example.com
  ```

#### Output

**Grant — Successful Output Example:**

```
granted account access for 2/2 users

"user id","user email","account id","account name","is successful"
"ca01b011","alice@example.com","00195229","Acme Corp","yes"
"ca0faae7","bob@example.com","00195229","Acme Corp","yes"
```

**Grant — Error Output Example:**

```
granted account access for 1/2 users

"user id","user email","account id","account name","is successful","error reason"
"ca01b011","alice@example.com","00195229","Acme Corp","yes",""
"ca0faae7","bob@example.com","00195229","Acme Corp","no","409"
```

**Revoke — Successful Output Example:**

```
revoked account access for 2/2 users

"user id","user email","account id","account name","is successful"
"ca01b011","alice@example.com","00195229","Acme Corp","yes"
"ca0faae7","bob@example.com","00195229","Acme Corp","yes"
```

---

# account - Manage User Accounts

## NAME

`account` - manage and interact with user accounts.

## SYNOPSIS

```
brivo video account [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `account` command allows you to manage reseller accounts, list all accounts, and switch between sub-accounts.

## COMMANDS

### add

Add a new account (only applicable for reseller accounts).

#### Usage:

```
brivo video account add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify account name.
- `--email [email]`
  Specify email.
- `--first-name [first-name]`
  Specify first name.
- `--last-name [last-name]`
  Specify last name.

#### Options:

- `--address [address]`
  Specify address.
- `--admin`
  Enable administrator permission for the initial user (default: false).
- `--city [city]`
  Specify city.
- `--cloud-retention [days]`
  Specify cloud retention days (default: 30).
- `--country [country]`
  Specify country.
- `--customer-id [customer-id]`
  Specify customer id.
- `--edition [edition]`
  Specify edition (supported values: standard, professional, enterprise) (default: standard).
- `--maximum-premise-retention [days]`
  Specify maximum premise retention days (default: 31).
- `--minimum-premise-retention [days]`
  Specify minimum premise retention days (default: 14).
- `--phone [phone]`
  Specify phone number.
- `--postal-code [postal-code]`
  Specify postal code.
- `--preview-resolution [resolution]`
  Specify preview video resolution (supported values: cif, std) (default: cif).
- `--state [state]`
  Specify state or province.
- `--video-resolution [resolution]`
  Specify video resolution (supported values: high, std, 1080P, 3MP, 4MP, 5MP, 10MP) (default: high).

#### EXAMPLES

- To add a new account:

```bash
brivo video account add --name 'My Account' --first-name 'John' --last-name 'Doe' --email 'john.doe@example.com'
```

#### Output

**Successful Output Example:**

```text
successfully added the account: (id: 00012345, name: My Account)
```

**Error Output Example:**

```text
error: unable to add account: the resource already exists (status: 409)
```

---

### list

List all sub-accounts (reseller accounts only).

#### Usage:

```
brivo video account list [options] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: account-id, account-name).

#### EXAMPLES

- To list all sub-accounts:

```bash
brivo video account list --header
```

- To list sub-accounts showing only IDs:

```bash
brivo video account list --include account-id
```

#### Output

```text
"account id","account name"
"12396029","John Doe"
"096564711","Deepa M K"
```

---

### switch

Switch to a sub-account or switch back to the reseller account (reseller accounts only).

#### Usage:

```
brivo video account switch [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the sub-account ID to switch to.
- `--name [name]`
  Specify the sub-account name to switch to.

#### EXAMPLES

- Switch to a sub-account by ID:

```bash
brivo video account switch --id <sub-account ID>
```

- Switch to a sub-account by name:

```bash
brivo video account switch --name "Capital Factory"
```

- Switch back to the reseller account:

```bash
brivo video account switch
```

#### Output

**Switch to sub-account:**

```
successfully switched to the account: Capital Factory (12396029)
```

**Switch back to reseller:**

```
successfully switched back to the reseller account: My Reseller Account (00064711)
```

#### Notes:

- Run without options to switch back to the reseller account from a sub-account.
- This command is only available to reseller accounts.

---

### delete

Delete an account (only applicable for reseller accounts).

#### Usage:

```
brivo video account delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the account to delete.
- `--name [name]`
  Specify name of the account to delete.

#### EXAMPLES

- Delete an account by id:

```bash
brivo video account delete --id <account ID>
```

- Delete an account by name:

```bash
brivo video account delete --name <account name>
```

#### Output

**Successful Output Example:**

```text
successfully deleted the account: Account One (00064711)
```

**Error Output Example:**

```text
error: unable to delete the account: the resource was not found (status: 404)
```

---

### set

Update settings for one or more accounts (only applicable for reseller accounts).

#### DESCRIPTION

The `account set` command allows you to update a specific setting for one or more accounts.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--name`, `--customer-id`) to target specific accounts.

#### Usage:

```
brivo video account set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <name>`
  Set the account name.
- `customer-id <customer-id>`
  Set the customer id.
- `edition <edition>`
  Set the account edition (supported values: standard, professional, enterprise).
- `status <status>`
  Set the account status (supported values: active, accountDisabled, loginDisabled).
- `email <email>`
  Set the email.
- `first-name <first-name>`
  Set the first name.
- `last-name <last-name>`
  Set the last name.
- `phone <phone>`
  Set the phone number.
- `country <country>`
  Set the country.
- `state <state>`
  Set the state or province.
- `city <city>`
  Set the city.
- `address <address>`
  Set the street address.
- `postal-code <postal-code>`
  Set the postal code.
- `two-factor-authentication --enable|--disable`
  Enable or disable forced two factor authentication.
- `advanced-settings --enable|--disable`
  Enable or disable permission to edit advanced settings.
- `billing-settings --enable|--disable`
  Enable or disable permission to edit billable settings.
- `device-management --enable|--disable`
  Enable or disable permission to add and delete devices.
- `operational-settings --enable|--disable`
  Enable or disable permission to edit operational settings.
- `video-privacy --enable|--disable`
  Enable or disable video privacy.

#### Common Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.

#### `account set two-factor-authentication` Options:

- `--enable`
  Enable forced two factor authentication.
- `--disable`
  Disable forced two factor authentication.

#### `account set advanced-settings` Options:

- `--enable`
  Enable permission to edit advanced settings.
- `--disable`
  Disable permission to edit advanced settings.

#### `account set billing-settings` Options:

- `--enable`
  Enable permission to edit billable settings.
- `--disable`
  Disable permission to edit billable settings.

#### `account set device-management` Options:

- `--enable`
  Enable permission to add and delete devices.
- `--disable`
  Disable permission to add and delete devices.

#### `account set operational-settings` Options:

- `--enable`
  Enable permission to edit operational settings.
- `--disable`
  Disable permission to edit operational settings.

#### `account set video-privacy` Options:

- `--enable`
  Enable video privacy.
- `--disable`
  Disable video privacy.

#### Selectors:

- `--id [id1, id2]`
  Filter by account ids (use '\*' to apply to all accounts).
- `--name [name]`
  Filter by account name.
- `--customer-id [id]`
  Filter by customer id.

#### EXAMPLES

- To rename an account by id:

```bash
brivo video account set name 'New Account Name' --id <account ID>
```

- To disable forced two factor authentication for an account by name:

```bash
brivo video account set two-factor-authentication --disable --name <account name>
```

- To enable permission to edit billable settings and save the result to CSV:

```bash
brivo video account set billing-settings --enable --id <account ID> --csv --header
```

#### Output

```text
Updated account for 1/1 account

"Account Id","Account Name","Is Successful"
"00064711","New Account Name","yes"
```

---

# archive - Manage Archives

## NAME

`archive` - manage and interact with archives.

## SYNOPSIS

```
brivo video archive [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `archive` command allows you to manage archives, including listing archives, downloading specific archives, and deleting archives.

## COMMANDS

### add

Create a folder in archive.

#### Usage:

```
brivo video archive add [options] [general options]
```

#### Options:

- `-n, --name [name]`
  Folder name (required).
- `--directory [directory]`
  Parent directory. Defaults to root. A leading `/` is prepended automatically if omitted.
- `--notes [notes]`
  Specify notes for the folder.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.

#### Examples:

- To create a folder in the root:

```bash
brivo video archive add --name "My Folder"
```

- To create a folder inside an existing directory:

```bash
brivo video archive add --name "Subfolder" --directory "/My Folder"
```

- To create a folder with notes:

```bash
brivo video archive add --name "My Folder" --notes "weekly exports"
```

---

### list

List all files and directories in the archive.

#### Usage:

```
brivo video archive list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  Display details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: path, type, size, is-shared, share-url, id).
- `-l, --long`
  Display type, size, created timestamp, shared status, share URL, and id.

#### Selectors:

- `--name [name]`
  Filter by file or directory name.
- `--directory [directory]`
  Filter by parent directory (e.g. `/Reports`).

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

#### Examples:

- To list all files and directories:

```bash
brivo video archive list
```

- To list files and directories in CSV format with headers:

```bash
brivo video archive list --csv --header
```

Output:

```
"Path"
"/Reports/"
"/Reports/Reports/"
"/Reports/Reports/video.mp4"
```

- To list the contents of a directory with extended details:

```bash
brivo video archive list --directory /Reports/Reports --long --csv --header
```

Output:

```
"Path","Type","Size","Created Timestamp","Is Shared","Share URL","Id"
"/Reports/Reports/video.mp4","video/mp4","4.05 MB","2026-03-09T05:10:48.493Z","no","-","550e8400-e29b-41d4-a716-446655440001"
```

- To list only selected columns:

```bash
brivo video archive list --include path,size --csv --header
```

Output:

```
"Path","Size"
"/Reports/Reports/video.mp4","4.05 MB"
```

- To search for files and directories by name:

```bash
brivo video archive list --name "video.mp4"
```

---

### delete

Delete an archive file by name or ID.

#### Usage:

```
brivo video archive delete [options] [general options]
```

#### Required Options:

Exactly one of the following options must be provided:

- `-n, --name [name]`
  specify the name of the archive file to delete.
- `--id [id]`
  specify the id of the archive file to delete.

#### General Options:

- `--call-time`
  display API response time.
- `-d, --debug`
  display detailed debug output.
- `-h, --help`
  display help.
- `--prompt`
  display user confirmation prompts.
- `--time`
  display time taken to execute the command.

#### Examples:

- To delete an archive by name:

```bash
brivo video archive delete --name "video.mp4"
```

- To delete an archive by id:

```bash
brivo video archive delete --id 550e8400-e29b-41d4-a716-446655440001
```

---

### set

Change the settings of archives (files and directories). The changes are applied to archives selected using the filter options.

#### Usage:

```bash
brivo video archive set <command> [options] [selectors] [general options]
```

#### Commands:

- `name` rename an archive.
- `note` set, replace, or remove the note of an archive.
- `share` enable or disable the public share link of an archive.
- `password` set or remove the password of the public share link.
- `expire` set or remove the expiry date of the public share link.

#### Selectors:

- `--id [id1, id2]` filter by archive ids (use `'*'` to apply to all archives).
- `-n, --name [name]` filter by archive name.
- `--directory [directory]` filter by parent directory (e.g. /Reports).

#### Common Options:

- `-f, --file-name [file name]` specify the name of the file where the output will be saved.
- `-g, --google-sheet` display details in csv format in google sheet.
- `--header` display column headers in the result.
- `--csv` display details in csv format.
- `--json` display details in json format.

#### General Options:

- `--prompt` display user confirmation prompts.
- `-h, --help` display help.
- `--call-time` display api response time.
- `-d, --debug` display detailed debug output.
- `--time` display time taken to execute the command.

#### Notes:

- At least one selector (`--id`, `--name`, or `--directory`) is required.
- `--id` cannot be combined with `--name` or `--directory`. Use either `--id` or the name/directory filters.

---

### set name

Rename an archive.

#### Usage:

```bash
brivo video archive set name <newName> [selectors] [general options]
```

#### Arguments:

- `<newName>` the new name of the archive.

#### Examples:

- To rename an archive:

```bash
brivo video archive set name "Updated Archive Name" --name 'cli-test'
```

---

### set note

Set, replace, or remove the note associated with an archive.

#### Usage:

```bash
brivo video archive set note <note> [selectors] [general options]
```

#### Arguments:

- `<note>` the note to set or replace. Provide an empty value (`""`) to remove the note.

#### Examples:

- To set or replace a note:

```bash
brivo video archive set note "Reviewed by security team" --name 'cli-test'
```

- To remove the note:

```bash
brivo video archive set note "" --name 'cli-test'
```

---

### set share

Enable or disable the public share link of an archive.

#### Usage:

```bash
brivo video archive set share [options] [selectors] [general options]
```

#### Options:

- `--enable` enable public share.
- `--disable` disable public share.

#### Examples:

- To enable the public share link:

```bash
brivo video archive set share --enable --name 'cli-test'
```

- To disable the public share link:

```bash
brivo video archive set share --disable --name 'cli-test'
```

#### Notes:

- One of `--enable` or `--disable` must be specified.

---

### set password

Set or remove the password associated with the public share link.

#### Usage:

```bash
brivo video archive set password [options] [selectors] [general options]
```

#### Options:

- `--password [value]` set share link password (min 6 characters).
- `--clear` remove share link password.

#### Examples:

- To set the share password using a prompt:

```bash
brivo video archive set password --password --name 'cli-test'
```

- To remove the share password:

```bash
brivo video archive set password --clear --name 'cli-test'
```

---

### set expire

Set or remove the expiry date of the public share link.

#### Usage:

```bash
brivo video archive set expire [options] [selectors] [general options]
```

#### Options:

- `--expire <expiry-date>` set share link expiry date (YYYYMMDDhhmmss.sss).
- `--never` set share link to never expire.

#### Examples:

- To set the expiry date of the public share link:

```bash
brivo video archive set expire --expire 20261231235959.999 --name 'cli-test'
```

- To remove the expiry date:

```bash
brivo video archive set expire --never --name 'cli-test'
```

---

# auditlog - Manage Audit logs

## NAME

`auditlog` - Manage audit log.

## SYNOPSIS

```
brivo video auditlog [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `auditlog` command allows you to list audit log.

## COMMANDS

### list

List audit logs.

#### Usage:

```
brivo video auditlog list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: user, audit-type, description).
- `-l, --long`
  Display details of audit log including user id, target type, target id, account id.

#### Selectors:

- `--audit-type [audit type]`
  Filter by audit type (supported values: notificationSent, notificationNotSent, create911Camera, createAction, updateAction, deleteAction, reportCreated, reportDeleted, createReportSchedule, deleteReportSchedule, updateReportSchedule, createRegister, updateRegister, deleteRegister, createAlert, clearAlert, getLayout, createLayout, deleteLayout, updateLayout, addPosSystem, updatePosSystem, deletePosSystem, createFile, deleteFile, updateFile, createLocation, updateLocation, deleteLocation, lprSearch, videoSearch, searchTransaction, bridgeSwap, createLprRule, updateLprRule, delteLprRule, createSensorGateway, deleteSensorGateway, updateSensorGateway, createSensor, deleteSensor, updateSensor, createRule, updateRule, deleteRule, createVehicleListEntry, updateVehicleListEntry, deleteVehicleListEntry, newVehiclesAdded, vehiclesDeleted, existingVehiclesUpdated, updateMeasurement, createRole, updateRole, deleteRole, createVehicleList, updateVehicleList, deleteVehicleList, createUserViaApplication, createUserViaSso, deleteUser, updateUser, userLogin, userLogout, forgotPassword, resetPassword, userSettingsSnapshot, updateUserRole, assignRoleToUser, unassignRoleToUser, acceptedTermsAndConditions, grantResourceToUser, ungrantResourceToUser, createMeasurementThreshold, deleteMeasurementThreshold, updateMeasurementThreshold, requestDownloaded, saveDownloaded, videoRecordStart, videoRecordEnd, viewVideoStart, viewVideoEnd, createExport, createGroup, updateGroup, deleteGroup, groupAssignmentRemove, groupAssignmentAdd, bulkCreateGroupAssignments, bulkDeleteGroupAssignments, assignUserToGroup, unassignUserToGroup, createAccount, deleteAccount, updateAccount, switchAccount, accountSettingsSnapshot, activateFirstResponders, deactivateFirstResponders, updateResponderCamera, removeResponderCamera, updateTransaction, createDevice, deleteDevice, updateDevice, devicesOn, devicesOff, deviceRestart, managedSwitchControl, managedSwitchUpdate, deviceSettingsSnapshot, openTunnel, closeTunnel, activeOutput0, activeOutput1, activeOutput2, activeOutput3, cameraSnapshot, audioSessionStarted, audioSessionFinished, createCameraShare, deleteCameraShare, updateCameraShare, cameraSwap, updateCameraAddress, upgradeDevice).
- `-e, --end-time [end time]`
  Filter by end time (defaults to current time).
- `-s, --start-time [start time]`
  Filter by start time (defaults to 10 minutes before the current time).
- `--target-id [target id]`
  Filter by target id.
- `--target-type [target type]`
  Filter by target type (supported values: notification, action, report, posRegister, alert, layout, posIntegration, file, location, analytic, lprRule, sensorGateway, sensor, rule, vehicleListEntry, measurement, role, vehicleList, user, measurementThreshold, video, group, account, posTransaction, device).
- `-u, --user-id [user id]`
  Filter by user id.

## EXAMPLES

- To list all audit logs with headers in CSV format:

```bash
brivo video auditlog list --header --csv
```

#### Output

```csv
"user","type","timestamp","description"
"Lakshmi Sai P(lpaspuleti+vs@een.com)","Create File","2025-10-07T09:43:17.851+00:00","File name "VSP Events Count Summary Report - 20251007094316035.html" created"
"Lakshmi Sai P(lpaspuleti+vs@een.com)","Create File","2025-10-07T09:43:17.461+00:00","File name "VSP Events Count Summary Report - 20251007094316035.csv" created"
```

- To list all audit logs for a specific time with target type file with headers in CSV and long list format:

```bash
brivo video auditlog list -s 20250328010101.000 -e 20250328010204.201 --target-type 'file' --csv --header -l
```

#### Output

```csv
"user","audit type name","timestamp","description","user id","target type","target id","account id"
"Harees Kumar(hkumar+vsp@een.com)","Create File","2025-11-27T06:43:31.466+00:00","File name "Worker Safety Monitoring Report - 20251127064330736.html" created","ca0c6b19","file","00052029","00052029"
"Harees Kumar(hkumar+vsp@een.com)","Create File","2025-11-27T06:43:31.142+00:00","File name "Worker Safety Monitoring Report - 20251127064330736.csv" created","ca0c6b19","file","00052029","00052029"
```

---

# availabledevices - Manage Available Devices

## NAME

`availabledevices` - manage available devices.

## SYNOPSIS

```
brivo video availabledevices [COMMAND] [OPTIONS]
```

## COMMANDS

### list

List of all devices found by the bridges in the account that have not yet been added.

#### Usage:

```
brivo video availabledevices list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display details of devices, including visibility by bridges, make, model, IP address.

#### Selectors:

- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esn.
- `--devicestate [state1, state2]`
  Filter by device state (supported values: notSupported, addable, inOtherAccount, unknown).
- `--devicetype [type1, type2]`
  Filter by device types (supported values: camera, speaker, display, multiCamera).

## EXAMPLES

- To list all available devices:

```bash
brivo video availabledevices list
```

- To list all available devices for a specific device type with debug option:

```bash
brivo video availabledevices list --devicetype 'camera, speaker' -d
```

---

# availablesensor - Manage Available Sensor Devices

## NAME

`availablesensor` - manage available sensor devices.

## SYNOPSIS

```
brivo video availablesensor [COMMAND] [OPTIONS]
```

## COMMANDS

### list

List all available sensor devices that can be added.

#### Usage:

```
brivo video availablesensor list [options] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

## EXAMPLES

- To list all available sensor devices with headers in CSV format:

```bash
brivo video availablesensor list --header --csv
```

#### Output

```csv
"guid","make","model","device type","state"
"A00M7A","Swift Sensors","SS3-103","sensorDevice","addable"
"A005BF","Swift Sensors","SS3-110","sensorDevice","addable"
```

---

# camera - Manage Cameras

## NAME

`camera` - Manage camera settings and operations

## SYNOPSIS

```
brivo video camera [COMMAND] [OPTIONS]
```

## COMMANDS

### list

List cameras.

#### Usage:

```
brivo video camera list [options] [selectors] [general options]
```

#### Options:

- `-A, --all`
  Display all cameras, including shared ones.
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `--direct`
  Display cameras which are direct to cloud.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate an HTML report with a table and charts.
- `--include [value1, value2]`
  Display associated items (supported values: esn, camera, bridge-esn, bridge, site, siteid, status, tag).
- `-l, --long`
  Display details of camera, including camera name, camera id, bridge id, bridge name, status, site name, site id, timezone, guid, tags, is shared, is direct, ip address, mac address, make, created at.
- `--shared`
  Display cameras that are shared.
- `-T, --tree`
  Display cameras and associated bridges in tree format.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- `--html` generates a self-contained HTML report: a table you can filter and sort, with charts.
- The report always shows the full camera details, so `--html` cannot be combined with `--long`, `--include`, `--header`, `--csv`, `--json`, `--google-sheet` or `--tree`.

#### Example

To list all cameras with specific fields in CSV format (with headers):

```bash
brivo video camera list --include 'esn,camera,bridge-esn,bridge,site,siteid,status,tag' --header --csv
```

To save an HTML report of the cameras of one site:

```bash
brivo video camera list --site 'Test Site - 1' --html -f cameras
```

#### Output

```csv
"camera id","camera name","bridge id","bridge name","site id","site name","status","tags"
"12345d7f","Test camera 1","10135b4a","Test bridge - 1","b583ace7-6ee2-450a-9f5a-15a8f7ffcd73","Test Site - 1","deviceOffline","109"
"13345d7f","Test camera 2","10135b4a","Test bridge - 2","b583ace7-6ee2-450a-9f5a-15a8f7ffcd73","Test Site - 2","online","108"
"14345d7f","Test camera 3","10135b4a","Test Site - 2","b583ace7-6ee2-450a-9f5a-15a8f7ffcd73","Test Site - 2","off","110"
```

---

### io

Manage camera io devices.

#### Usage:

```
brivo video camera io [COMMAND] [OPTIONS]
```

#### Commands:

- `list`
  List io ports for all io-capable cameras.
- `set`
  Set io port settings.

---

#### list

List io ports for all io-capable cameras.

##### Usage:

```
brivo video camera io list [options] [selectors] [general options]
```

##### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display additional io port details including default status, icon enabled, icon on screen, status, and record on active.

##### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--port-id [id1, id2]`
  Filter by port id.
- `--port-name [name1, name2]`
  Filter by port name.
- `--port-type [type]`
  Filter by port type (supported values: `input`, `output`).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

##### Example

To list all io ports across all io-capable cameras:

```bash
brivo video camera io list
```

To list io ports for cameras in a specific site, in long format:

```bash
brivo video camera io list --site 'Site Name' --long
```

To filter by specific port names:

```bash
brivo video camera io list --port-name 'Input 1, Output 1'
```

##### Output

```
Camera                    Camera Id   Port Name   Port Id   Enabled   Type
Test Camera               12345d7f    Input 1     1         true      input
Test Camera               12345d7f    Output 1    2         false     output
```

---

#### set

Set io port settings for io-capable cameras.

##### Usage:

```
brivo video camera io set [parameter] [value] [options] [selectors] [general options]
```

##### Parameters:

- `enable`
  Enable the io port.
- `disable`
  Disable the io port.
- `record-on-active`
  Enable or disable recording when the io port is active (use `--enable` or `--disable`).
- `show-icon`
  Enable or disable the icon for the io port (use `--enable` or `--disable`).
- `name <name>`
  Set the name of the io port.
- `default-status <status>`
  Set the default status of the io port (values: `open`, `closed`).
- `icon <icon>`
  Set the icon for the io port (values: `siren`, `light`, `dot`, `door`, `bell`).

##### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--enable`
  Enable the setting (required for: record-on-active, show-icon; cannot be used with `--disable`).
- `--disable`
  Disable the setting (required for: record-on-active, show-icon; cannot be used with `--enable`).

##### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--port-id [id1, id2]`
  Filter by port id.
- `--port-name [name1, name2]`
  Filter by port name.
- `--port-type [type]`
  Filter by port type (values: `input`, `output`).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

##### EXAMPLES

```bash
# Enable io port for a specific camera
brivo video camera io set enable --esn 12345

# Disable io port on a specific port
brivo video camera io set disable --esn 12345 --port-name 'Output 1'

# Enable record on active for cameras in a site
brivo video camera io set record-on-active --enable --site 'Site Name'

# Show icon for a specific output port
brivo video camera io set show-icon --enable --esn 12345 --port-name 'Output 1'

# Rename a port
brivo video camera io set name 'Door Sensor' --esn 12345 --port-id 1

# Set default status to open for input ports
brivo video camera io set default-status open --esn 12345 --port-type input

# Set icon for an output port
brivo video camera io set icon siren --esn 12345 --port-name 'Output 1'
```

##### Output

When running a `camera io set` subcommand with `--csv` and `--header`, the output is in CSV format.

```
"Camera Id","Camera Name","Port Id","Port Name","Is Successful"
"12345d7f","Test Camera","1","Input 1","yes"
"12345d7f","Test Camera","2","Output 1","yes"
```

---

### get

Get camera settings and analytics.

#### DESCRIPTION

The `camera get` command allows you to get a specific setting for one or more cameras.
You can specify the setting to retrieve as `<parameter>`.
You can use selectors (like `--esn`, `--tag`, `--site`, etc.) to target specific cameras.

#### Usage:

```
brivo video camera get [parameters] [options] [selectors] [general options]
```

#### Parameters:

- `audio`
  Get audio settings (Is audio enabled or not).
- `camera-name`
  Get the camera name.
- `password`
  Get the camera password.
- `username`
  Get the camera username.
- `preview-update-rate`
  Get the preview video update rate (in ms).
- `preview-quality`
  Get the preview video quality.
- `preview-resolution`
  Get the preview video resolution.
- `preview-transmit-mode`
  Get the preview video transmit mode (values: onDemand, always, background, event).
- `video-capture-mode`
  Get the video capture mode.
- `video-quality`
  Get the video quality.
- `video-resolution`
  Get the video resolution.
- `video-transmit-mode`
  Get the video transmit mode.
- `cloud-retention`
  Get the cloud retention days.
- `minimum-premise-retention`
  Get the minimum premise retention days.
- `maximum-premise-retention`
  Get the maximum premise retention days.
- `scene-analytics`
  Get scene analytics (Is scene analytics enabled or not).
- `cloud-preview-only`
  Get cloud-preview-only status (If the camera is under CMVR, return "Yes" or "No" depending on whether cloud-preview-only is enabled. If the camera is not under CMVR, return "-" instead of "yes" or "no").

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by on camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `--tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Get audio settings
brivo video camera get audio --esn 12345

# Get preview update rate and save as CSV
brivo video camera get preview-update-rate --bridge-esn 12345 --csv -f update-rate.csv

# Get scene analytics for all cameras and export to Google Sheets with headers
brivo video camera get scene-analytics -g --header
```

#### Output

When running a `camera get audio` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

```
"camera id","camera name","is audio enabled"
"10062dd9","0000","no"
```

---

### set

Edit camera's settings.

#### DESCRIPTION

The `camera set` command allows you to update a specific setting for one or more cameras.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--esn`, `--tag`, `--site`, etc.) to target specific cameras.

#### Usage:

```
brivo video camera set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `audio`
  Enable or disable audio (use --enable or --disable).
- `camera-name <camera-name>`
  Set the camera name.
- `password <password>`
  Set the camera password.
- `username <username>`
  Set the camera username.
- `preview-update-rate <preview-update-rate>`
  Set the preview video update rate (in ms).
- `preview-quality <preview-quality>`
  Set the preview video quality.
- `preview-resolution <preview-resolution>`
  Set the preview video resolution.
- `preview-transmit-mode <preview-transmit-mode>`
  Set the preview video transmit mode.
- `video-capture-mode <video-capture-mode>`
  Set the video capture mode.
- `video-quality <video-quality>`
  Set the video quality.
- `video-resolution <video-resolution>`
  Set the video resolution.
- `video-transmit-mode <video-transmit-mode>`
  Set the video transmit mode.
- `cloud-retention <cloud-retention-days>`
  Set the cloud retention days.
- `minimum-premise-retention <minimum-premise-retention-days>`
  Set the minimum premise retention days.
- `maximum-premise-retention <maximum-premise-retention-days>`
  Set the maximum premise retention days.
- `scene-analytics`
  Enable or disable scene analytics (use --enable or --disable).
- `cloud-preview-only`
  Enable or disable cloud-preview-only.
- `site`
  Set the site.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--enable`
  Enable the setting (required for: audio, cloud-preview-only, scene-analytics; cannot be used with `--disable`).
- `--disable`
  Disable the setting (required for: audio, cloud-preview-only, scene-analytics; cannot be used with `--enable`).

#### `camera set site` Options:

- `--new-site [site-name]`
  Specify the new site by name.
- `--new-id [site-id]`
  Specify the new site by id.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns(use '\*' to apply to all cameras).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by status.
- `--tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Enable audio for specific cameras
brivo video camera set audio --enable --esn 12345

# Set preview update rate and save as CSV
brivo video camera set preview-update-rate 5000 --bridge-esn 12345 --csv -f update-rate.csv

# Set video quality
brivo video camera set video-quality high --esn 12345

# Enable scene analytics for all cameras and export to Google Sheets
brivo video camera set scene-analytics --enable --esn '*' -g --header

# Move a specific camera to a different site by site name
brivo video camera set site --new-site 'Branch Office' --esn '1007b4fb'

# Move a specific camera to a different site by site id
brivo video camera set site --new-id 'abc123' --esn '1007b4fb'

# Move all cameras to a new site
brivo video camera set site --new-site 'Branch Office' --esn '*'
```

#### Output

When running a `camera set` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```text
Updated camera for 1/1 camera

"camera id","camera name","camera status","is successful"
"1002257a","93 Test Bengaluru Operations Room - PoS demo test","online","yes"
```

**Error Output Example:**

```text
Updated camera for 0/1 camera

"camera id","camera name","camera status","is successful","error reason"
"100457e6","Mobotix","online","no","Invalid argument: microphoneEnabled (response status: 400)"
```

**Scripting/AI Usage Notes:**

- The first line indicates how many cameras were updated successfully.
- The CSV output can be parsed to check the `"is successful"` column for `"yes"` or `"no"`.
- If an error occurs, the `"error reason"` column will contain the error message.
- This format is ideal for automation: scripts can check for `"yes"`/`"no"` and handle errors accordingly.

#### NOTES:

- `camera set site`: `--new-site` and `--new-id` options are mutually exclusive.

---

### delete

Delete a camera from the bridge.

#### Usage:

```
brivo video camera delete [options] [general options]
```

#### Options:

- `--esn [esn]`
  Specify esn of the camera to delete.
- `--name [name]`
  Specify name of the camera to delete.

#### EXAMPLES

- To delete a camera by ESN:

```bash
brivo video camera delete --esn '1007b4fb'
```

- To delete a camera by name:

```bash
brivo video camera delete --name 'My Camera'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the camera: My Camera (1007b4fb) from the bridge
```

**Error Output Example:**

```text
error: unable to delete the camera: My Camera (1007b4fb) from the bridge: not found (status: 404)
```

---

### add

Add camera to bridge.

#### Usage:

```
brivo video camera add <esn> [options] [general options]
```

#### Argument:

- `<esn>`
  ESN of the bridge to which the camera will be added.

#### Required Options:

- `-C, --camera-name [camera name]`
  Specify name of the camera.
- `--guid [guid]`
  Specify GUID of the camera.

#### Options:

- `-c, --cloud-retention-days [cloud retention days]`
  Set cloud retention days for the camera.
- `-p, --password [password]`
  Set camera password.
- `-s, --scene [scene]`
  Set the camera's scene.
- `-S, --site [site]`
  Set site id of the camera.
- `-t, --tag [tag1, tag2]`
  Set camera tags.
- `-u, --username [username]`
  Set camera username.

---

### streamstatus

Get camera stream status.

#### Usage:

```
brivo video camera streamstatus [options] [general options]
```

#### Required Options:

- `-e, --end-time [end time]`
  Specify end time of the camera stream.
- `-s, --start-time [start time]`
  Specify start time of the camera stream.

#### Optional Options:

- `--esn [esn1, esn2]`
  Filter by camera esns.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-S, --stream-type [stream type]`
  Filter by stream type for the camera.

#### Notes:

- `stream-type` can be **"fullvideo"** or **"preview"**.
- `start-time` can be **"-1h"** (one hour before current time).
- `end-time` can be **"now"** (current time).

---

### purgelist

Get camera purging and duty cycle.

#### Usage:

```
brivo video camera purgelist [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify end time for purging.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display camera details including esn, bridge esn, status, resolution, cloud retention days.
- `-s, --start-time [start time]`
  Specify start time for purging.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by on site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- If you haven't specified any start-time and end-time, it will take the last 24 hours as default timestamps.

---

### i-summary

Get camera installer summary.

#### Usage:

```
brivo video camera i-summary [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display the details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display the details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display details of installer summary, including duty cycle, preview size, video size, update rate (s), bandwidth speed/mode, cloud retention, minimum on premise retention, maximum on premise retention, cloud preview only (pr1), stream type.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

---

### availability

Get camera availability.

#### Usage:

```
brivo video camera availability [options] [selectors] [general options]
```

#### Required Options:

- `-s, --start-time [start time]`
  Specify start time for video.

#### Optional Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify end time for video.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-N, --no-check`
  Display all available data, including unchecked items.
- `-p, --preview-availability`
  Display preview recording status along with camera availability.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by on site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- This command only supports a maximum of 200 devices and a seven-day time range.

---

### addtag

The `camera addtag` command allows you to add tags to camera.
It can accept multiple tags, you can use selectors (like `--esn`, `--tag`, `--site`, etc.) to target specific cameras.

#### Usage:

```
brivo video camera addtag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be added to the cameras.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns(use '\*' to apply to all cameras)
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# add tags newtag, test to camera with esn 1234
brivo video camera addtag 'new tag, test' --esn '1234'

# add tags test to camera with bridge esn 0987 and camera status online
brivo video camera addtag 'test' --bridge-esn '0987' --status 'online'
```

#### Output

When running a `camera addtag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"camera id","camera name","camera tags","is successful","error reason"
"1234","Wiktoria regression 140525","new tag, testing","yes",""
```

**Error Output Example:**

```csv
"camera id","camera name","camera tags","is successful","error reason"
"1234","Wiktoria regression 140525","new tag, testing","no","Internal Server Error (response status: unknown)"
```

---

### deletetag

The `camera deletetag` command allows you to delete tags from selected cameras.
It can accept multiple tags, you can use selectors (like `--esn`, `--tag`, `--site`, etc.) to target specific cameras.

#### Usage:

```
brivo video camera deletetag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be deleted from the cameras.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns(use '\*' to apply to all cameras)
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# delete tags newtag from camera with esns 1234,5678 give output in csv format with header:
brivo video camera deletetag 'new tag' --esn '1234, 5678' --csv --header

# delete tags test, new tag in cameras with bridge esn 0987 and camera status online:
brivo video camera deletetag 'test, new tag' --bridge-esn '0987' --status 'online'

```

#### Output

When running a `camera deletetag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"camera id","camera name","camera tags","is successful","error reason"
"1007bdb3","Hanwha LPR Camera","lpr testing - 2.4.0","yes",""
```

**Error Output Example:**

```csv
"camera id","camera name","camera tags","is successful","error reason"
"100276a7","Wiktoria regression 140525","new tag, testing","no","Internal Server Error (response status: unknown)"
```

---

# bridge - Manage Bridges

## NAME

`bridge` - manage and interact with bridges and associated cameras.

## SYNOPSIS

```
brivo video bridge [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `bridge` command allows you to manage bridges, list their status, check availability, pull logs, and update camera settings.

## COMMANDS

### list

List all bridges.

#### Usage:

```
brivo video bridge list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate a chart in an HTML file.
- `--include [value1, value2]`
  Display associated items (supported values: esn).
- `-l, --long`
  Display details of bridges, including bridge id, bridge name, serial number, tags, connection status, timezone, site id, site name, mac address, guid, IP address, created timestamp, number of cameras online, cloud bandwidth measured - last 7 days (mega bits per seconds), realtime bandwidth - last 7 days (mega bits per seconds), background bandwidth (background + on-demand) - last 7 days (mega bits per seconds).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [esn1, esn2]`
  Filter by bridge esns.
- `--status [status]`
  Filter by status.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Actions:

- If `--html` is specified, generate a bridge list report.
- If `--json` is specified, list bridges in JSON format.
- Handle other combinations of options to perform various listing and reporting tasks.

#### Example

To list all bridge ESNs in CSV format (with headers):

```bash
brivo video bridge list --include 'esn' --header --csv
```

#### Output

```csv
"bridge id"
"100479d5"
"1002f572"
```

---

### get

Get bridge settings.

#### DESCRIPTION

The `bridge get` command allows you to get a specific setting for one or more bridges.
You can specify the setting to retrieve as `<parameter>`.
You can use selectors (like `--bridge-esn`, `--tag`, `--site`, etc.) to target specific bridges.

#### Usage:

```
brivo video bridge get [parameters] [options] [selectors] [general options]
```

#### Parameters:

- `bandwidth-mode`
  Get bandwidth-mode.
- `bandwidth-limit`
  Get bandwidth-limit.
- `bridge-name`
  Get bridge-name.
- `local-display-browser`
  Get local-display-browser (Is local display browser enabled or not).
- `local-display-monitor`
  Get local-display-monitor (Is local display monitor enabled or not).
- `media-shortcut`
  Get media-shortcut (Is media shortcut enabled or not).
- `rtsp-auth`
  Get rtsp-auth (Is RTSP auth enabled or not).
- `rtsp-stream`
  Get rtsp-stream (Is RTSP stream enabled or not).
- `site-name`
  Get site-name.
- `upnp`
  Get universal plug and play (UPnP) (Is UPnP enabled or not).
- `video-standard`
  Get video-standard.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by status.
- `--tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Get bandwidth mode for a specific bridge
brivo video bridge get bandwidth-mode --bridge-esn BRIDGE123

# Get bandwidth limit for multiple bridges and export as CSV
brivo video bridge get bandwidth-limit --bridge bridge1,bridge2 --csv -f bandwidth.csv

# Get bridge name for all bridges at a site
brivo video bridge get bridge-name --site "Main Office"

# Check if local display browser is enabled
brivo video bridge get local-display-browser --bridge-esn BRIDGE123

# Check if local display monitor is enabled
brivo video bridge get local-display-monitor --bridge-esn BRIDGE123

# Check if media shortcut is enabled for all bridges
brivo video bridge get media-shortcut

# Check if RTSP authentication is enabled
brivo video bridge get rtsp-auth --bridge-esn BRIDGE123

# Check if RTSP streaming is enabled
brivo video bridge get rtsp-stream --bridge-esn BRIDGE123

# Check if UPnP is enabled for all bridges with a specific tag
brivo video bridge get upnp --tag warehouse

# Get video standard for bridges at a site and export to Google Sheets with headers
brivo video bridge get video-standard --site-id SITE123 -g --header

# Get site-name for every bridge
brivo video bridge get site-name
```

#### Output

When running a `bridge get bandwidth-mode` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

```
"bridge id","bridge name","bandwidth mode"
"1007fda2","406+ LPR Test Bengaluru Server room","percent"
"100b7c74","420 LPR test","percent"
```

---

### availability

Get bridge availability details.

#### Usage:

```
brivo video bridge availability [options] [selectors] [general options]
```

#### Required Options:

- `-s, --start-time [start time]`
  Specify video start time.

#### Optional Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify video end time; ensure that the --start-time option is used.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-N, --no-check`
  Display all available data.

#### Selectors:

- `--esn [esn1, esn2]`
  Filter by bridge ESNs.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

---

### qlstreammetrics

Pull logs from the archiver/bridge.

#### Usage:

```
brivo video bridge qlstreammetrics [options] [general options]
```

#### Required Options:

- `--esn [esn1, esn2]`
  Specify esns of the bridge.

#### Optional Options:

- `-c, --count [count]`
  Specify the number of annotations to return.
- `-e, --end-time [end time]`
  Specify the end time.
- `-E, --events`
  Display events of the bridge.
- `-p, --performance`
  Display performance metrics of the bridge.
- `-s, --start-time [start time]`
  Specify the start time.
- `-S, --summary`
  Display summarized data.

## Note:

- Along with `--esn`, one of `--events` or `--performance` must be specified.

---

## EXAMPLES

- To list all bridges:

```bash
brivo video bridge list
```

- To check the bridges with status online:

```bash
brivo video bridge list --status 'online'  --html
```

- To get availability information for a bridge:

```bash
brivo video bridge availability --esn [esn1, esn2] --start-time [start time] --end-time [end time]
```

---

### set

Edit bridge settings.

#### DESCRIPTION

The `bridge set` command allows you to update a specific setting for one or more bridges.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--bridge-esn`, `--tag`, `--site`, etc.) to target specific bridges.

#### Usage:

```
brivo video bridge set [parameter] [value] [options] [selectors] [general options]
```

#### Note:

- When setting bandwidth-limit, the value is automatically interpreted and converted based on the selected bandwidth-mode (fixed, percent, or minimum).
- Users only need to provide the numeric value — the system handles the necessary conversion internally.
- When bandwidth-mode is set to minimum, the bandwidth limit is automatically set to the minimum allowed value and any provided limit is ignored.

#### Parameters:

- `bandwidth-limit <bandwidth-limit>`
  Set bandwidth limit.
- `bandwidth-mode <bandwidth-mode>`
  Set bandwidth mode (values: fixed, percent, minimum).
- `bridge-name <bridge-name>`
  Set the bridge name.
- `local-display-browser`
  Enable or disable local display via browser (use --enable or --disable).
- `local-display-monitor`
  Enable or disable local display via monitor (use --enable or --disable).
- `media-shortcut`
  Enable or disable media shortcut (use --enable or --disable).
- `rtsp-auth`
  Enable or disable RTSP auth (use --enable or --disable).
- `rtsp-stream`
  Enable or disable bridge RTSP stream (use --enable or --disable).
- `site-name <site-name>`
  Set the site name.
- `upnp`
  Enable or disable universal plug and play (UPnP) (use --enable or --disable).
- `video-standard <video-standard>`
  Set video standard (values: ntsc, pal).

#### Common Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.
- `--enable`
  Enable the setting (required for: local-display-browser, local-display-monitor, media-shortcut, rtsp-auth, rtsp-stream, upnp; cannot be used with `--disable`).
- `--disable`
  Disable the setting (required for: local-display-browser, local-display-monitor, media-shortcut, rtsp-auth, rtsp-stream, upnp; cannot be used with `--enable`).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs (use '\*' to apply to all bridges).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by status.
- `--tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Enable RTSP stream for specific bridges
brivo video bridge set rtsp-stream --enable --bridge 'first_bridge, second_bridge'

# Set bridge-name and save as CSV
brivo video bridge set bridge-name 'new bridge name' --bridge-esn 12345 --csv -f update-bridge-name.csv

# Disable local display via monitor for bridges on the site given
brivo video bridge set local-display-monitor --disable --site 'site name'

# Enable media-shortcut for all bridges and export results to Google Sheets
brivo video bridge set media-shortcut --enable --bridge-esn '*' -g --header

# Set bandwidth mode as percent for specific bridge ESNs
brivo video bridge set bandwidth-mode percent --bridge-esn '1007fda2,10035b4a'

# Set bandwidth limit as 50 for specified bridge
brivo video bridge set bandwidth-limit 50 --bridge-esn '1007fda2'

# Set video-standard as ntsc for the bridges in site 'Eagle Eye Bangalore'
brivo video bridge set video-standard ntsc --site 'Eagle Eye Bangalore'

# Enable upnp for the specified bridge
brivo video bridge set upnp --bridge-esn '1007fda2' --enable

# Disable rtsp auth for the specified bridge
brivo video bridge set rtsp-auth --bridge-esn '1007fda2' --disable

# Set site-name for a specific bridge
brivo video bridge set site-name 'Hari Test' --bridge-esn '1007fda2'
```

#### Output

When running a `bridge set` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
Updated bridge for 1/1 bridge

"bridge id","bridge name","bridge status","is successful"
"1007fda2","406+ LPR Test Bengaluru Server room","online","yes"
```

**Error Output Example:**

```csv
Updated bridge for 0/1 bridge

"bridge id","bridge name","bridge status","is successful","error reason"
"100b7c74","420 LPR test","deviceOffline","no","Internal Server Error (response status: Unable to communicate with a device. Please try again later.)"
```

#### NOTES:

- The `video-standard` parameter is only applicable to bridges with analog inputs.
  Attempting to set it on unsupported bridges may result in an error.
- When updating `bandwidth-mode`, the existing bandwidth limit is preserved automatically.
  You do not need to specify `bandwidth-limit` again.
- If `bandwidth-mode` is set to `minimum`, the bandwidth limit will be set to `0`.
- Some cameras require `upnp` for discovery. Enable it only if needed.
  All upnp devices will appear under available cameras.
- `bridgeRtspEnabled` allows cameras on the bridge to be streamed in full resolution over the local network.
- `bridgeRtspAuth` secures RTSP streams with a username and password; disabling it makes the stream publicly accessible via the RTSP URL.

**Scripting/AI Usage Notes:**

- The first line indicates how many bridges were updated successfully.
- The CSV output can be parsed to check the `"is successful"` column for `"yes"` or `"no"`.
- If an error occurs, the `"error reason"` column will contain the error message.
- This format is ideal for automation: scripts can check for `"yes"`/`"no"` and handle errors accordingly.

---

### addtag

The `bridge addtag` command allows you to add tags to bridge.
It can accept multiple tags, you can use selectors (like `--bridge-esn`, `--tag`, `--site`, etc.) to target specific bridges.

#### Usage:

```
brivo video bridge addtag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be added to the bridges.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [esn1, esn2]`
  Filter by bridge ESNs (use '\*' to apply to all bridges).
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# add tags 'newtag, testtag' to bridge with esn 1234
brivo video bridge addtag 'new tag, test' --bridge-esn '1234'

# add tags 'clitag' to bridge in site 'Eagle Eye India 1' and status online
brivo video bridge addtag 'clitag' --site 'Eagle Eye India 1' --status 'online'
```

#### Output

When running a `bridge addtag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"bridge id","bridge name","bridge tags","is successful","error reason"
"1007fda2","406+ LPR Test Bengaluru Server room","Test, amsterdam, test1, bengaluru test 2, newtag, testtag","yes",""
```

**Error Output Example:**

```csv
"bridge id","bridge name","bridge tags","is successful","error reason"
"1007fda2","406+ LPR Test Bengaluru Server room","Test, amsterdam, test1, bengaluru test 2","no","Not Found (response status: unknown)"
```

---

### deletetag

The `bridge deletetag` command allows you to delete tags from selected bridges.
It can accept multiple tags, you can use selectors (like `--bridge-esn`, `--tag`, `--site`, etc.) to target specific bridges.

#### Usage:

```
brivo video bridge deletetag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be deleted from the bridges.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [esn1, esn2]`
  Filter by bridge ESNs (use '\*' to apply to all bridges).
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# delete tags 'new tag, new tag' from bridge with esn '1234' give output in csv format with header:
brivo video bridge deletetag 'new tag, test' --bridge-esn '1234' --csv --header

# delete tag 'clitag' from bridges in site 'Eagle Eye India 1' with status online:
brivo video bridge deletetag 'test, new tag' --site 'Eagle Eye India 1' --status 'online'

```

#### Output

When running a `bridge deletetag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"bridge id","bridge name","bridge tags","is successful","error reason"
"1007fda2","406+ LPR Test Bengaluru Server room","Test, amsterdam, test1, bengaluru test 2","yes","-"
```

**Error Output Example:**

```csv
"bridge id","bridge name","bridge tags","is successful","error reason"
"1007fda2","406+ LPR Test Bengaluru Server room","Test, amsterdam, test1, bengaluru test 2","no","Not Found (response status: unknown)"
```

---

### add

Add a bridge.

#### Usage:

```
brivo video bridge add [options] [general options]
```

#### Required Options:

- `--connect-id [connect id]`  
  Specify connect id of the bridge.
- `--name [name]`
  Specify name of the bridge.

#### Options:

- `-S, --site [site]`
  Specify site name of the bridge.
- `--site-id [site id]`
  Specify the site id of the bridge.
- `-t, --tag [tag1, tag2]`
  Specify bridge tags.

#### EXAMPLES

- To add a bridge with name 'cli bridge test' and connect id 'dfadf-fdaf-gggh' with site name 'Hari site' :

```bash
brivo video bridge add --name 'cli bridge test' --connect-id dfadf-fdaf-gggh --site 'Hari site'
```

#### Output

**Successful Output Example:**

```text
successfully added the bridge: (id: 100eb9fc)
```

**Error Output Example:**

```text
error: unable to add bridge: not found (status: 404)
```

### delete

Delete a bridge.

#### Usage:

```
brivo video bridge delete [options] [general options]
```

#### Options:

- `--esn [esn]`
  Specify ESN of the bridge to delete.
- `--name [name]`
  Specify name of the bridge to delete.

#### EXAMPLES

- To delete a bridge by ESN:

```bash
brivo video bridge delete --esn '100eb9fc'
```

- To delete a bridge by name:

```bash
brivo video bridge delete --name 'My Bridge'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the bridge: My Bridge (100eb9fc)
```

**Error Output Example:**

```text
 error: unable to delete the bridge: not found (status: 404)
```

---

# switch - Manage Switches

## NAME

`switch` - manage and interact with switches.

## SYNOPSIS

```
brivo video switch [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `switch` command allows you to manage switches and list switch status.

## COMMANDS

### list

List switches.

#### Usage:

```
brivo video switch list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. (supported values: id, name, bridge-esn, bridge, status).
- `-l, --long`
  Display details of switches including bridge id, bridge name, visibility by bridges, switch status, port count, account id.

#### Selectors:

- `--id [id1, id2]`
  Filter by switch ids.
- `--name [name]`
  Filter by switch name.

## EXAMPLES

- To list all switches:

```bash
brivo video switch list --header --csv
```

#### Output

```csv
"switch name","switch id"
"Aut_v3_Switch_Bridge1","a7459fd0-0169-5eca-8588-17fc6c695f81"
"Switch","ac246e13-82b3-5ff7-99de-de6e4b75e64e"
```

- To list all switches with the specified ids with headers in CSV and long list format:

```bash
brivo video switch list --id '1234, 6788' -l --header --csv
```

#### Output

```csv
"switch name","switch id","bridge id","bridge name","visible by bridges","switch status","port count","account id"
"Aut_v3_Switch_Bridge1","a7459fd0-0169-5eca-8588-17fc6c695f81","10035b4a","501 LPR Test Bengaluru Server Roomsss","406+ LPR Test Bengaluru Server room","online","8","00052029"
"Switch","ac246e13-82b3-5ff7-99de-de6e4b75e64e","-","-","DB 15 LPR Test Bridge","off","-","00052029"
```

---

### set

Update switch settings.

#### DESCRIPTION

The `switch set` command allows you to update a specific setting for one or more switches.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--name`) to target specific switches.

#### Usage:

```
brivo video switch set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `switch-name <switch-name>`
  Set the switch name.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--id [id1, id2]`
  Filter by switch ids.
- `--name [name]`
  Filter by switch name.

#### EXAMPLES

```bash
# Set switch name by id
brivo video switch set switch-name 'New-name' --id '8870a430-8598-5499-90ae-96b51d2606dc'

# Set switch name by current name and save as CSV
brivo video switch set switch-name 'New-name' --name 'Old-name' --csv -f update-switch-name.csv
```

#### Output

When running a `switch set switch-name` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
successfully updated switch details for 1/1 switch

"switch id","switch name","is successful"
"8870a430-8598-5499-90ae-96b51d2606dc","New-name","yes"
```

**Error Output Example:**

```csv
successfully updated switch details for 0/1 switch

"switch id","switch name","is successful","error reason"
"8870a430-8598-5499-90ae-96b51d2606dc","Old-name","no","unable to update switch details: not found (response status: 404)"
```

#### NOTES:

- At least one selector (`--id` or `--name`) must be provided.

**Scripting/AI Usage Notes:**

- The first line indicates how many switches were updated successfully.
- The CSV output can be parsed to check the `"is successful"` column for `"yes"` or `"no"`.
- If an error occurs, the `"error reason"` column will contain the error message.
- This format is ideal for automation: scripts can check for `"yes"`/`"no"` and handle errors accordingly.

# tag - Manage Tags

## NAME

`tag` - manage and interact with tags.

## SYNOPSIS

```
brivo video tag [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `tag` command allows you to list tags visible to the current user.

## COMMANDS

### list

List tags.

#### Usage:

```
brivo video tag list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--name [name]`
  Filter by tag name.

## EXAMPLES

- To list all tags:

```bash
brivo video tag list --header --csv
```

#### Output

```csv
"tag name"
"lobby"
"lpr"
```

- To list tags matching a name filter, with headers in CSV:

```bash
brivo video tag list --name lpr --header --csv
```

#### Output

```csv
"tag name"
"lpr"
"lpr 2.4.1 testing"
"lprtesting"
```

# sensor - Manage Sensors

## NAME

`sensor` - manage and interact with sensors.

## SYNOPSIS

```
brivo video sensor [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `sensor` command allows you to manage sensors, list all available sensors, and delete sensors.

## COMMANDS

### delete

Delete a sensor.

#### Usage:

```
brivo video sensor delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the ID of the sensor to delete.
- `--name [name]`
  Specify the name of the sensor to delete.

#### EXAMPLES

- To delete a sensor by id:

```bash
brivo video sensor delete --id '834978'
```

- To delete a sensor by name:

```bash
brivo video sensor delete --name 'My Sensor'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the sensor: My Sensor (834978)
```

**Error Output Example:**

```text
error: unable to delete the sensor: not found (status: 404)
```

---

### add

Add a sensor.

#### Usage:

```
brivo video sensor add [options] [general options]
```

#### Required Options:

- `--guid [guid]`
  Specify guid of the sensor.
- `-n, --name [name]`
  Specify name of the sensor.

#### Options:

- `-c, --camera [camera]`
  Specify camera name of the sensor.
- `--camera-esn [camera esn]`
  Specify camera esn of the sensor.
- `--notes [notes]`
  Specify notes for the sensor.
- `-S, --site [site]`
  Specify site name of the sensor.
- `--site-id [site id]`
  Specify site id of the sensor.

> **Note:** `--site` and `--site-id` cannot be used together. Similarly, `--camera` and `--camera-esn` cannot be used together.

#### EXAMPLES

- To add a sensor with name 'BOX1 test' and guid 'abc123':

```bash
brivo video sensor add --name 'BOX1 test' --guid abc123
```

- To add a sensor and associate it with a site by name:

```bash
brivo video sensor add --name 'BOX1 test' --guid abc123 --site 'Eagle Eye Office'
```

- To add a sensor and associate it with a camera by ESN:

```bash
brivo video sensor add --name 'BOX1 test' --guid abc123 --camera-esn 100abc12
```

#### Output

**Successful Output Example:**

```text
successfully added the sensor: (id: 465772)
```

**Error Output Example:**

```text
error: unable to add sensor: not found (status: 404)
```

### list

List all sensors.

#### Usage:

```
brivo video sensor list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: battery-level, bluetooth-signal, gateway-id, gateway-name, id, name, site, site-id, status).
- `-l, --long`
  Display details of sensor including gateway name, gateway id, battery level, bluetooth signal, site name, site id, status, primary camera name, primary camera id, created timestamp, time zone, notes

#### Selectors:

- `--camera [camera1, camera2]`
  Filter by camera names.
- `--camera-esn [esn1, esn2]`
  Filter by camera esns.
- `--gateway-id [id1, id2]`
  Filter by sensor gateway ids.
- `--gateway-name [name1, name2]`
  Filter by sensor gateway names.
- `--id [id1, id2]`
  Filter by sensor ids.
- `--name [name1, name2]`
  Filter by sensor names.
- `--property-type [type1, type2]`
  Filter by property type (supported values: temperature, humidity, vibration, speed, door, electricCurrent, electricPotentialDC, electricResistance, angle, waterPresence, contact, activity, voltagePresence, button, pressure, volumeFlow, distance, concentration, motor, quantity, force, illuminance, siren, rotation, soundPressureLevel, mass, value, volume, electricPotentialAC, power, soilMoisture, airQuality, count, density, health, comfort, vape).
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--threshold-level [level1, level2]`
  Filter by threshold level (supported values: none, normal, warning, critical, unknown).

## EXAMPLES

- To list all sensors with header in CSV format:

```bash
brivo video sensor list --header --csv
```

#### Output

```csv
"id","sensor name"
"465772","BOX1 test"
"176038","BOX2"
"834978","BOX3"
```

- To list all sensors with ids 834978, 199109 with header in long list and CSV format:

```bash
brivo video sensor list --id '834978,199109' --header --csv --long
```

#### Output

```csv
"id","sensor name","gateway name","gateway id","battery level","bluetooth signal","site name","site id","status", "primary camera name", "primary camera id","created timestamp","time zone","notes"
"834978","BOX3","Gateway A","347624","100","-59","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","-","-", "2025-05-21T14:10:44+00:00","US/Central","SS3-101 (A00DQA)"
"199109","PARKING LOT 1","Gateway A","347624","100","-63","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","-","-","2025-05-21T12:41:49+00:00","US/Central","SS3-101 (A00DL0)"
```

- To list all sensors under a specific gateway by name:

```bash
brivo video sensor list --gateway-name 'Gateway 1' --header --csv
```

- To list all sensors at a site by name:

```bash
brivo video sensor list --site 'Eagle Eye Office' --header
```

- To list sensors associated with a specific camera:

```bash
brivo video sensor list --camera 'Parking Lot Camera' --header
```

- To list sensors of a specific property type:

```bash
brivo video sensor list --property-type 'temperature' --header
```

- To list sensors filtered by threshold level:

```bash
brivo video sensor list --threshold-level 'warning' --header
```

- To list sensors filtered by property type and threshold level:

```bash
brivo video sensor list --property-type 'temperature' --threshold-level 'critical' --header
```

### set

Update sensor settings.

#### DESCRIPTION

The `sensor set` command allows you to update a specific setting for one or more sensors.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--name`, `--site`, etc.) to target specific sensors.

#### Usage:

```
brivo video sensor set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `camera`
  Set the primary camera.
- `sensor-name <sensor-name>`
  Set the sensor name.
- `site`
  Set the site.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### `sensor set camera` Options:

- `--new-esn [camera-esn]`
  Specify the new primary camera by ESN.
- `--new-camera [camera-name]`
  Specify the new primary camera by name.

#### `sensor set site` Options:

- `--new-site [site-name]`
  Specify the new site by name.
- `--new-id [site-id]`
  Specify the new site by id.

#### Selectors:

- `--camera [camera1, camera2]`
  Filter by camera names.
- `--camera-esn [esn1, esn2]`
  Filter by camera ESNs.
- `--gateway-id [id1, id2]`
  Filter by sensor gateway ids.
- `--gateway-name [name1, name2]`
  Filter by sensor gateway names.
- `--id [id1, id2]`
  Filter by sensor IDs (use '\*' to apply to all sensors).
- `--name [name1, name2]`
  Filter by sensor names.
- `--property-type [type1, type2]`
  Filter by property type.
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--threshold-level [level1, level2]`
  Filter by threshold level (supported values: none, normal, warning, critical, unknown).

#### EXAMPLES

```bash
# Rename a specific sensor
brivo video sensor set sensor-name 'New Sensor Name' --id '834978'

# Rename all sensors on a site
brivo video sensor set sensor-name 'Lobby Sensor' --site 'Eagle Eye Office'

# Move a specific sensor to a different site by site name
brivo video sensor set site --new-site 'Branch Office' --id '834978'

# Move all sensors under a gateway to a new site by site id
brivo video sensor set site --new-id 'abc123' --gateway-name 'Gateway A'

# Move all sensors to a new site
brivo video sensor set site --new-site 'Branch Office' --id '*'

# Set the primary camera for a specific sensor by camera name
brivo video sensor set camera --new-camera 'Parking Lot Camera' --id '834978'

# Set the primary camera for a specific sensor by camera ESN
brivo video sensor set camera --new-esn 'abc12345' --id '834978'

# Set the primary camera for all sensors
brivo video sensor set camera --new-camera 'Front Door Camera' --id '*'

# Rename a sensor and export the result to CSV
brivo video sensor set sensor-name 'Updated Name' --id '834978' --csv --header
```

#### Output

When running a `sensor set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated sensor for 1/1 sensor device

"Sensor Id","Sensor Name","Is Successful"
"834978","Updated Name","yes"
```

**Error Output Example:**

```csv
Updated sensor for 0/1 sensor device

"Sensor Id","Sensor Name","Is Successful","Error Reason"
"834978","BOX3","no","internal server error (response status: 500)"
```

#### NOTES:

- Use `--id '*'` to apply a setting to all sensors. This cannot be combined with other selectors.
- `sensor set camera`: `--new-camera` resolves the camera name to an ESN automatically; `--new-esn` uses the ESN directly. These two options are mutually exclusive.
- `sensor set site`: `--new-site` resolves the site name to a site ID automatically; `--new-id` uses the site ID directly. These two options are mutually exclusive.

---

# measurement - Manage Measurements

## NAME

`measurement` - manage and interact with measurements.

## SYNOPSIS

```
brivo video measurement [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `measurement` command allows you to list all available measurements and update their settings.

## COMMANDS

### list

List all measurements.

#### Usage:

```
brivo video measurement list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: id, name, property-type, sensor-id, sensor-name, last-reading, threshold-level).
- `-l, --long`
  Display details of measurement including sensor id, camera id, site id, display unit, available display units, category, offset, precision, min warning, min critical, max warning, max critical, preferred and created timestamp.

#### Selectors:

- `--camera [camera1, camera2]`
  Filter by camera names.
- `--camera-esn [esn1, esn2]`
  Filter by camera esns.
- `--id [id1, id2]`
  Filter by measurement ids.
- `--name [name1, name2]`
  Filter by measurement names.
- `--non-preferred`
  Filter to show only non-preferred measurements.
- `--preferred`
  Filter to show only preferred measurements.
- `--property-type [type]`
  Filter by property type (supported values: activity, airQuality, angle, button, comfort, concentration, contact, count, density, distance, door, electricCurrent, electricPotentialAC, electricPotentialDC, electricResistance, force, health, humidity, illuminance, mass, motor, power, pressure, quantity, rotation, siren, soilMoisture, soundPressureLevel, speed, temperature, vape, value, vibration, voltagePresence, volume, volumeFlow, waterPresence).
- `--sensor-id [id1, id2]`
  Filter by sensor ids.
- `--sensor-name [name1, name2]`
  Filter by sensor names.
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [id1, id2]`
  Filter by site ids.
- `--threshold-level [level1, level2]`
  Filter by threshold levels (supported values: critical, none, normal, unknown, warning).

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `--time`
  Display time taken to execute the command.

## EXAMPLES

- To list all measurements with header in CSV format:

```bash
brivo video measurement list --header --csv
```

#### Output

```csv
"id","measurement name","property type","last reading","threshold level","sensor","site"
"meas-001","Temperature Sensor Reading","temperature","72.3 F","normal","BOX1 test","Eagle Eye Office"
"meas-002","Humidity Reading","humidity","45.1 %","normal","BOX2","Eagle Eye Office"
```

- To list preferred measurements only:

```bash
brivo video measurement list --preferred --header
```

- To list non-preferred measurements only:

```bash
brivo video measurement list --non-preferred --header
```

- To list measurements by sensor name:

```bash
brivo video measurement list --sensor-name 'BOX1 test' --header
```

- To list measurements at a site:

```bash
brivo video measurement list --site 'Eagle Eye Office' --header
```

- To list measurements by property type:

```bash
brivo video measurement list --property-type 'temperature' --header
```

- To list measurements filtered by threshold level:

```bash
brivo video measurement list --threshold-level 'critical,warning' --header
```

- To list measurements associated with a specific camera:

```bash
brivo video measurement list --camera 'Parking Lot Camera' --header
```

- To list measurements with long output including threshold details:

```bash
brivo video measurement list --header --long
```

- To list measurements with only specific fields:

```bash
brivo video measurement list --include 'name,last-reading,threshold-level' --header
```

### set

Edit measurement settings.

#### DESCRIPTION

The `measurement set` command allows you to update a specific setting for one or more measurements.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--sensor-name`, `--site`, etc.) to target specific measurements.

#### Usage:

```
brivo video measurement set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `camera`
  Set the primary camera.
- `display-unit <display-unit>`
  Set the display unit for measurement values (must be one of the measurement's available display unit types).
- `offset <offset>`
  Set the measurement offset value.
- `precision <precision>`
  Set the number of decimal places or smallest increment for the measurement.
- `preference`
  Enable or disable measurement preference.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### `measurement set camera` Options:

- `--new-esn [camera-esn]`
  Specify the new primary camera by ESN.
- `--new-camera [camera-name]`
  Specify the new primary camera by name.

#### `measurement set preference` Options:

- `--enable`
  Enable measurement preference.
- `--disable`
  Disable measurement preference.

#### Selectors:

- `--camera [camera1, camera2]`
  Filter by camera names.
- `--camera-esn [esn1, esn2]`
  Filter by camera ESNs.
- `--id [id1, id2]`
  Filter by measurement IDs (use '\*' to apply to all measurements).
- `--name [name1, name2]`
  Filter by measurement names.
- `--non-preferred`
  Filter to show only non-preferred measurements.
- `--preferred`
  Filter to show only preferred measurements.
- `--property-type [type]`
  Filter by property type.
- `--sensor-id [id1, id2]`
  Filter by sensor ids.
- `--sensor-name [name1, name2]`
  Filter by sensor names.
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [id1, id2]`
  Filter by site ids.
- `--threshold-level [level1, level2]`
  Filter by threshold levels.

#### EXAMPLES

```bash
# Enable preference for a specific measurement
brivo video measurement set preference --enable --id 'meas-001'

# Disable preference for all measurements on a sensor
brivo video measurement set preference --disable --sensor-name 'BOX1 test'

# Set the primary camera for a measurement by camera name
brivo video measurement set camera --new-camera 'Parking Lot Camera' --id 'meas-001'

# Set the primary camera for a measurement by camera ESN
brivo video measurement set camera --new-esn 'abc12345' --id 'meas-001'

# Set the primary camera for all measurements
brivo video measurement set camera --new-camera 'Front Door Camera' --id '*'

# Set the display unit for a measurement
brivo video measurement set display-unit 'celsius' --id 'meas-001'

# Set the offset for measurements at a site
brivo video measurement set offset '0.5' --site 'Eagle Eye Office'

# Set the precision for a specific measurement
brivo video measurement set precision '2' --id 'meas-001'

# Update a measurement and export the result to CSV
brivo video measurement set precision '2' --id 'meas-001' --csv --header
```

#### Output

When running a `measurement set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated measurement for 1/1 measurement

"Measurement Id","Measurement Name","Is Successful"
"meas-001","Temperature Sensor Reading","yes"
```

**Error Output Example:**

```csv
Updated measurement for 0/1 measurement

"Measurement Id","Measurement Name","Is Successful","Error Reason"
"meas-001","Temperature Sensor Reading","no","invalid display unit type. supported values: celsius, fahrenheit (response status: unknown)"
```

#### NOTES:

- Use `--id '*'` to apply a setting to all measurements. This cannot be combined with other selectors.
- `measurement set camera`: `--new-camera` resolves the camera name to an ESN automatically; `--new-esn` uses the ESN directly. These two options are mutually exclusive.
- `measurement set preference`: `--enable` and `--disable` are mutually exclusive; exactly one must be provided.
- `measurement set display-unit`: the value must be one of the measurement's available display unit types; otherwise the update is reported as a failure for that measurement.
- `measurement set offset` expects a numeric value; `measurement set precision` expects a non-negative integer.
- Measurements with a property type of `vape`, `health`, or `comfort`, or that have `editable` set to `false`, only allow updates to the `preference` and primary camera fields. Other parameters (`display-unit`, `offset`, `precision`) will be rejected by the backend for these measurements and reported as failures in the output.

---

# measurementthreshold - Manage Measurement Thresholds

## NAME

`measurementthreshold` - manage and interact with measurement thresholds.

## SYNOPSIS

```
brivo video measurementthreshold [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `measurementthreshold` command allows you to list, add, update and delete measurement thresholds.

## COMMANDS

### add

Add a measurement threshold.

#### Usage:

```
brivo video measurementthreshold add [options] [general options]
```

#### Required Options:

- `--display-unit [display-unit-type]`
  Specify display unit for the selected property type.
- `--max-critical [value]`
  Specify maximum critical threshold value.
- `--max-warning [value]`
  Specify maximum warning threshold value.
- `--min-critical [value]`
  Specify minimum critical threshold value.
- `--min-warning [value]`
  Specify minimum warning threshold value.
- `--property-type [property-type]`
  Specify property type (supported values: temperature, humidity, vibration, speed, door, electricCurrent, electricPotentialDC, electricResistance, angle, waterPresence, contact, activity, voltagePresence, button, pressure, volumeFlow, distance, concentration, motor, quantity, force, illuminance, siren, rotation, soundPressureLevel, mass, value, volume, electricPotentialAC, power, soilMoisture, airQuality, count, density, health, comfort, vape).

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--time`
  Display time taken to execute the command.

## EXAMPLES

- To add a measurement threshold:

```bash
brivo video measurementthreshold add --property-type temperature --display-unit fahrenheit --max-critical 10 --min-critical 7 --max-warning 9 --min-warning 8
```

#### Output

```
successfully added the measurement threshold: temperature-fahrenheit-1782360385528 (id: 2428fda3-389f-48ce-b062-85875dd6b2e2)
```

### delete

Delete a measurement threshold by id or name.

#### Usage:

```
brivo video measurementthreshold delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the id of the measurement threshold to delete.
- `--name [name]`
  Specify the name of the measurement threshold to delete.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `--time`
  Display time taken to execute the command.

## EXAMPLES

- To delete a measurement threshold by name:

```bash
brivo video measurementthreshold delete --name 'Degrees Threshold'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the measurement threshold: Degrees Threshold (2428fda3-389f-48ce-b062-85875dd6b2e2)
```

**Error Output Example:**

```text
error: multiple measurement thresholds found with the same name, please use the --id option
```

### list

List all measurement thresholds.

#### Usage:

```
brivo video measurementthreshold list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display only the specified fields (supported values: id, name, property-type, display-unit-type, min-warning, min-critical, max-warning, max-critical, measurement-ids, measurement-names).
- `-l, --long`
  Display measurement threshold details including display unit type, editable, measurement names, measurement ids and created timestamp.

#### Selectors:

- `--id [id1, id2]`
  Filter by measurement threshold ids.
- `--measurement-id [id1, id2]`
  Filter by measurement ids.
- `--measurement-name [name1, name2]`
  Filter by measurement names.
- `--name [name1, name2]`
  Filter by measurement threshold names.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `--time`
  Display time taken to execute the command.

## EXAMPLES

- To list all measurement thresholds with header in CSV format:

```bash
brivo video measurementthreshold list --header --csv
```

#### Output

```csv
"id","name","property type","min warning","min critical","max warning","max critical"
"2428fda3-389f-48ce-b062-85875dd6b2e2","Degrees Threshold","temperature","8","7","9","10"
```

- To list measurement thresholds filtered by id:

```bash
brivo video measurementthreshold list --id '2428fda3-389f-48ce-b062-85875dd6b2e2' --header
```

- To list measurement thresholds filtered by name:

```bash
brivo video measurementthreshold list --name 'Degrees Threshold' --header
```

- To list measurement thresholds associated with specific measurements by id:

```bash
brivo video measurementthreshold list --measurement-id '00001106,00001107' --header
```

- To list measurement thresholds associated with specific measurements by name:

```bash
brivo video measurementthreshold list --measurement-name 'Sensor A,Sensor B' --header
```

- To list measurement thresholds with long output:

```bash
brivo video measurementthreshold list --header --long
```

#### Output

```csv
"id","name","property type","min warning","min critical","max warning","max critical","display unit type","editable","measurement names","measurement ids","created timestamp"
"2428fda3-389f-48ce-b062-85875dd6b2e2","Degrees Threshold","temperature","8","7","9","10","fahrenheit","No","Sensor A, Sensor B","00001106, 00001107","2021-04-22T00:00:00.000Z"
```

- To list measurement thresholds with only specific fields:

```bash
brivo video measurementthreshold list --include 'name,property-type,measurement-names' --header
```

### set

Update measurement threshold settings.

#### DESCRIPTION

The `measurementthreshold set` command allows you to update a specific field for one or more measurement thresholds.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (like `--id`, `--name`, etc.) to target specific thresholds.

#### Usage:

```
brivo video measurementthreshold set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `display-unit <display-unit>`
  Set the display unit type.
- `max-critical <value>`
  Set the max critical value.
- `min-critical <value>`
  Set the min critical value.
- `max-warning <value>`
  Set the max warning value.
- `min-warning <value>`
  Set the min warning value.
- `name <threshold-name>`
  Set the measurement threshold name.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--id [id1, id2]`
  Filter by measurement threshold IDs (use `'*'` to apply to all measurement thresholds).
- `--measurement-id [id1, id2]`
  Filter by measurement ids.
- `--measurement-name [name1, name2]`
  Filter by measurement names.
- `--name [name1, name2]`
  Filter by measurement threshold names.

#### EXAMPLES

```bash
# Rename a specific measurement threshold
brivo video measurementthreshold set name 'Degrees Threshold' --id '2428fda3-389f-48ce-b062-85875dd6b2e2'

# Set display unit type for all thresholds associated with a measurement
brivo video measurementthreshold set display-unit 'celsius' --measurement-name 'Sensor A'

# Update the max critical value for a specific threshold
brivo video measurementthreshold set max-critical 15 --id '2428fda3-389f-48ce-b062-85875dd6b2e2'

# Update the min critical value for all thresholds
brivo video measurementthreshold set min-critical 5 --id '*'

# Update the max warning value filtered by threshold name
brivo video measurementthreshold set max-warning 12 --name 'Degrees Threshold'

# Update the min warning value and export results
brivo video measurementthreshold set min-warning 6 --id '2428fda3-389f-48ce-b062-85875dd6b2e2' --csv --header
```

#### Output

When running a `measurementthreshold set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated measurement threshold for 1/1 measurement threshold

"threshold id","threshold name","is successful"
"2428fda3-389f-48ce-b062-85875dd6b2e2","Degrees Threshold","yes"
```

**Error Output Example:**

```csv
Updated measurement threshold for 0/1 measurement threshold

"threshold id","threshold name","is successful","error reason"
"2428fda3-389f-48ce-b062-85875dd6b2e2","Degrees Threshold","no","internal server error (response status: 500)"
```

#### NOTES:

- Use `--id '*'` to apply a setting to all measurement thresholds. This cannot be combined with other selectors.

---

# sensorgateway - Manage Sensor Gateways

## NAME

`sensorgateway` - manage and interact with sensor gateways.

## SYNOPSIS

```
brivo video sensorgateway [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `sensorgateway` command allows you to manage sensor gateways and list all available sensor gateways.

## COMMANDS

### list

List all sensor gateways.

#### Usage:

```
brivo video sensorgateway list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: gateway-id, id, name, notes, serial-number, site, site-id, status, time-zone).
- `-l, --long`
  Display details of sensor gateway including status, site name, site id, serial number, gateway id, time zone, notes, global IP, IP used by bridge, adapters.

#### Selectors:

- `--id [id1, id2]`
  Filter by sensor gateway ids.
- `--name [name1, name2]`
  Filter by sensor gateway names.
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.

## EXAMPLES

- To list all sensor gateways with header in CSV format:

```bash
brivo video sensorgateway list --header --csv
```

#### Output

```csv
"id","name"
"abc123","Gateway A"
"def456","Gateway B"
```

- To list all sensor gateways with full details:

```bash
brivo video sensorgateway list --header --long --csv
```

#### Output

```csv
"id","name","status","site name","site id","serial number","gateway id","time zone","notes","global ip","ip used by bridge","adapters"
"50052875","CF16 Gateway 1","online","Capital Factory (Austin)","c23563aa-50f3-4d9d-9f8d-533bdb521a92","1000000086b12f92","BJA84M6B","America/Kentucky/Louisville","-","10.0.97.58","-","88:a2:9e:02:ca:0c (10.0.97.58)"
"50064626","CF1 Voltron Gateway","online","Capital Factory (Austin)","c23563aa-50f3-4d9d-9f8d-533bdb521a92","10000000199a28fd","BJA83GXB","US/Central","test","10.0.100.88","-","88:a2:9e:02:d9:ff (10.0.100.88)"
```

- To list sensor gateways at a specific site:

```bash
brivo video sensorgateway list --site 'Eagle Eye Office' --header
```

- To list sensor gateways filtered by id:

```bash
brivo video sensorgateway list --id 'abc123,def456' --header
```

- To list sensor gateways with selected fields only:

```bash
brivo video sensorgateway list --include 'id,name,status,site' --header
```

### set

Update sensor gateway settings.

#### DESCRIPTION

The `sensorgateway set` command allows you to update a specific setting for one or more sensor gateways.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (like `--id`, `--name`, `--site`, etc.) to target specific gateways.

#### Usage:

```
brivo video sensorgateway set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <gateway-name>`
  Set the sensor gateway name.
- `site`
  Set the site.
- `notes <notes>`
  Set the notes.
- `timezone <time-zone>`
  Set the time zone (e.g. `America/Chicago`).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### `sensorgateway set site` Options:

- `--new-site [site-name]`
  Specify the new site by name.
- `--new-id [site-id]`
  Specify the new site by id.

#### Selectors:

- `--id [id1, id2]`
  Filter by sensor gateway IDs (use `'*'` to apply to all sensor gateways).
- `--name [name1, name2]`
  Filter by sensor gateway names.
- `--site [site1, site2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.

#### EXAMPLES

```bash
# Rename a specific sensor gateway
brivo video sensorgateway set name 'New Gateway Name' --id 'gw-001'

# Rename all sensor gateways at a site
brivo video sensorgateway set name 'Lobby Gateway' --site 'Eagle Eye Office'

# Rename all sensor gateways
brivo video sensorgateway set name 'Updated Gateway' --id '*'

# Move a specific gateway to a different site by site name
brivo video sensorgateway set site --new-site 'Branch Office' --id 'gw-001'

# Move a specific gateway to a different site by site id
brivo video sensorgateway set site --new-id 'abc123' --id 'gw-001'

# Move all gateways to a new site
brivo video sensorgateway set site --new-site 'Branch Office' --id '*'

# Update notes for a specific gateway
brivo video sensorgateway set notes 'Replaced unit' --id 'gw-001'

# Set the time zone for a specific gateway
brivo video sensorgateway set timezone 'America/Chicago' --id 'gw-001'

# Set the time zone for all gateways and export results
brivo video sensorgateway set timezone 'America/New_York' --id '*' --csv --header
```

#### Output

When running a `sensorgateway set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated sensor gateway for 1/1 sensor gateway

"Gateway Id","Gateway Name","Is Successful"
"gw-001","New Gateway Name","yes"
```

**Error Output Example:**

```csv
Updated sensor gateway for 0/1 sensor gateway

"Gateway Id","Gateway Name","Is Successful","Error Reason"
"gw-001","Gateway One","no","internal server error (response status: 500)"
```

#### NOTES:

- Use `--id '*'` to apply a setting to all sensor gateways. This cannot be combined with other selectors.

---

# speaker - Manage Speakers

## NAME

`speaker` - manage and interact with speakers.

## SYNOPSIS

```
brivo video speaker [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `speaker` command allows you to manage speakers.

## COMMANDS

### list

#### Usage:

```
brivo video speaker list [options] [selectors] [general options]
```

List speakers.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: id, name).
- `-l, --long`
  Display details of speaker, including tags, site id, site name, status, GUID, account id, is shared, speaker make, visible by bridges

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridge names.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `--id [id1, id2]`
  Filter by speaker ids.
- `--name [name1, name2]`
  Filter by speaker names.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status1, status2]`
  Filter by speaker status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

- To list all speakers with headers in CSV format:

```bash
brivo video speaker list --csv --header
```

#### Output

```csv
"id","name","bridge id","bridge name"
"1006cefc","Speaker AXIS C1310-E","10017196","401 AI - Parking Lot 1"
"10017fd3","Speaker EN-SDUH-001a","10017196","401 AI - Parking Lot 1"
```

- To list all speakers with bridge esn '10017196', speaker id '1006cefc,10017fd3,100bddf1' with headers in CSV and long list format:

```bash
brivo video speaker list --bridge-esn '10017196' --id '1006cefc,10017fd3,100bddf1' -l --csv --header
```

#### Output

```csv
"id","name","bridge id","bridge name","tags","site name","site id","status","guid","account id","is shared","speaker make","visible by bridges"
"1006cefc","Speaker AXIS C1310-E","10017196","401 AI - Parking Lot 1","","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","f4a89085-35ee-40f0-ac44-7b2fcc5ffe2c","00159662","no","axis","401 AI - Parking Lot 1 (10017196)"
"10017fd3","Speaker EN-SDUH-001a","10017196","401 AI - Parking Lot 1","parking lot 1,EN-SDUH-001a","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","50436373-38ae-6f1c-0001-a2c0a4202fc4","00159662","no","eagle eye networks","401 AI - Parking Lot 1 (10017196)"
```

### set

Edit speaker settings.

#### DESCRIPTION

The `speaker set` command allows you to update a specific setting for one or more speakers.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--name`, `--site`, etc.) to target specific speakers.

#### Usage:

```
brivo video speaker set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `audio-mode <audio-mode>`
  Mode of audio communication (supported values: disabled, talkDown, twoWayAudio).
- `protocol <protocol>`
  Audio communication protocol (supported values: sip).
- `sip-password <sip-password>`
  Password to authenticate sip sessions.
- `sip-username <sip-username>`
  Username to authenticate sip sessions.
- `site-name <site-name>`
  Set the site name.
- `speaker-name <speaker-name>`
  Set the speaker name.
- `speaker-password <speaker-password>`
  Password to communicate with the devices.
- `speaker-username <speaker-username>`
  Username to communicate with the devices.

#### Common Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridge names.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `--id [id1, id2]`
  Filter by speaker IDs (use '\*' to apply to all speakers).
- `--name [name1, name2]`
  Filter by speaker names.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status1, status2]`
  Filter by speaker status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Set speaker name for a specific speaker
brivo video speaker set speaker-name 'new speaker name' --id '100b69e9'

# Set site name for a speaker
brivo video speaker set site-name 'Eagle Eye Office' --id '100b69e9'

# Set protocol for all speakers
brivo video speaker set protocol 'sip' --id '*'

# Set audio mode for speakers on a specific site
brivo video speaker set audio-mode twoWayAudio --site 'Eagle Eye Office'

# Set SIP username for a speaker
brivo video speaker set sip-username 'sipuser' --id '100b69e9'

# Set SIP password for a speaker
brivo video speaker set sip-password 'sippass123' --id '100b69e9'

# Set speaker username for all speakers and export to CSV
brivo video speaker set speaker-username 'admin' --id '*' --csv --header

# Set speaker password for speakers with a specific tag
brivo video speaker set speaker-password 'pass123' --tag 'floor-1'
```

#### Output

When running a `speaker set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated speaker for 1/1 speaker

"Speaker Id","Speaker Name","Is Successful"
"100b69e9","EN-SDUH-001a","yes"
```

**Error Output Example:**

```csv
Updated speaker for 0/1 speaker

"Speaker Id","Speaker Name","Is Successful","Error Reason"
"100b69e9","EN-SDUH-001a","no","internal server error (response status: 500)"
```

#### NOTES:

- Use `--id '*'` to apply a setting to all speakers. This cannot be combined with other selectors.
- `audio-mode` must be one of: `disabled`, `talkDown`, `twoWayAudio`.
- `sip-username` and `sip-password` update the `sipCredentials` object on the speaker settings API.
- `main-username` and `main-password` update the `mainCredentials` object on the speaker settings API.
- `speaker-username` and `speaker-password` update the `mainCredentials` object on the speaker settings API.

### get

Get speaker settings.

#### DESCRIPTION

The `speaker get` command allows you to get a specific setting for one or more speakers.
You can specify the setting to retrieve as `<parameter>`.
You can use selectors (like `--id`, `--name`, `--site`, etc.) to target specific speakers.

#### Usage:

```
brivo video speaker get [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `audio-mode`
  Mode of audio communication.
- `protocol`
  Audio communication protocol.
- `sip-password`
  Password to authenticate SIP sessions.
- `sip-username`
  Username to authenticate SIP sessions.
- `site-name`
  Site name.
- `speaker-name`
  Speaker name.
- `speaker-password`
  Password to communicate with the devices.
- `speaker-username`
  Username to communicate with the devices.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridge names.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `--id [id1, id2]`
  Filter by speaker IDs.
- `--name [name1, name2]`
  Filter by speaker names.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status1, status2]`
  Filter by speaker status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Get speaker name for a specific speaker
brivo video speaker get speaker-name --id '100b69e9'

# Get site name for all speakers at a site
brivo video speaker get site-name --site 'Eagle Eye Office'

# Get protocol for all speakers
brivo video speaker get protocol --csv --header

# Get audio mode for speakers with a specific tag
brivo video speaker get audio-mode --tag 'floor-1'

# Get SIP username for a specific speaker
brivo video speaker get sip-username --id '100b69e9'

# Get SIP password for a specific speaker
brivo video speaker get sip-password --id '100b69e9'

# Get speaker username for all speakers and export to CSV
brivo video speaker get speaker-username --csv --header

# Get speaker password for speakers on a specific bridge
brivo video speaker get speaker-password --bridge-esn '10017196'
```

#### Output

When running a `speaker get` command with `--csv` and `--header`, the output will be in CSV format.

```csv
"speaker id","speaker name","protocol"
"100b69e9","EN-SDUH-001a","sip"
```

### add

Add a speaker to a bridge.

#### Usage:

```
brivo video speaker add <esn> [options] [general options]
```

#### Arguments:

- `<esn>`
  ESN of the bridge to which the speaker will be added.

#### Required Options:

- `--guid [guid]`
  Specify GUID of the speaker.
- `-n, --name [name]`
  Specify name of the speaker.
- `-r, --registration-strategy [strategy]`
  Set how the speaker is added to the system (supported values: discoveredSip).

#### Options:

- `--admin-username [username]`
  Set username for admin.
- `--admin-password [password]`
  Set password for admin.
- `--sip-password [password]`
  Set password to authenticate SIP sessions.
- `--sip-port [port]`
  Set the port to which SIP requests should be sent from the bridge (applicable for SIP speakers) (default: 5060).
- `--sip-username [username]`
  Set username to authenticate SIP sessions.
- `--site [site name]`
  Set site name of the speaker.
- `--site-id [site id]`
  Set site ID of the speaker.
- `--speaker-password [password]`
  Set password to communicate with the device.
- `--speaker-username [username]`
  Set username to communicate with the device.
- `-t, --tag [tag1, tag2]`
  Set speaker tags.

#### EXAMPLES

```bash
# Add a speaker to a bridge using discoveredSip strategy
brivo video speaker add '10017196' --guid 'f4a89085-35ee-40f0-ac44-7b2fcc5ffe2c' --name 'Speaker EN-SDUH-001a' --registration-strategy discoveredSip

# Add a speaker with SIP credentials and a specific site
brivo video speaker add '10017196' --guid 'f4a89085-35ee-40f0-ac44-7b2fcc5ffe2c' --name 'Speaker AXIS C1310-E' --registration-strategy discoveredSip --sip-username 'sipuser' --sip-password 'sippass123' --sip-port 5060 --site 'Eagle Eye Office'

# Add a speaker with tags and admin credentials
brivo video speaker add '10017196' --guid 'f4a89085-35ee-40f0-ac44-7b2fcc5ffe2c' --name 'Lobby Speaker' --registration-strategy discoveredSip --admin-username 'admin' --admin-password 'adminpass' --tag 'lobby'
```

#### Output

**Successful Output Example:**

```
Successfully added the speaker: (id: 1006cefc)
```

#### NOTES:

- `--guid`, `--name`, and `--registration-strategy` are required options.
- Only one of `--site` or `--site-id` should be used at a time.
- `--sip-port` is only applicable for SIP speakers (default: 5060).

## EXAMPLES

- To list all speakers with headers in CSV format:

```bash
brivo video speaker list --csv --header
```

#### Output

```csv
"id","name","bridge id","bridge name"
"1006cefc","Speaker AXIS C1310-E","10017196","401 AI - Parking Lot 1"
"10017fd3","Speaker EN-SDUH-001a","10017196","401 AI - Parking Lot 1"
```

- To list all speakers with bridge esn '1234', speaker id '54321,3455,2445' with headers in CSV and long list format:

```bash
brivo video speaker list --bridge-esn '10017196' --id '1006cefc,10017fd3,100bddf1' -l --csv --header
```

#### Output

```csv
"id","name","bridge id","bridge name","tags","site name","site id","status","guid","account id","is shared","speaker make","visible by bridges"
"1006cefc","Speaker AXIS C1310-E","10017196","401 AI - Parking Lot 1","","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","f4a89085-35ee-40f0-ac44-7b2fcc5ffe2c","00159662","no","axis","401 AI - Parking Lot 1 (10017196)"
"10017fd3","Speaker EN-SDUH-001a","10017196","401 AI - Parking Lot 1","parking lot 1,EN-SDUH-001a","Eagle Eye Office","0f8aedc1-af82-4950-97e5-8c154668c961","online","50436373-38ae-6f1c-0001-a2c0a4202fc4","00159662","no","eagle eye networks","401 AI - Parking Lot 1 (10017196)"
```

### delete

Delete a speaker from the bridge.

#### Usage:

```
brivo video speaker delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the ID of the speaker to delete.
- `--name [name]`
  Specify the name of the speaker to delete.

#### EXAMPLES

- To delete a speaker by id:

```bash
brivo video speaker delete --id '1006cefc'
```

- To delete a speaker by name:

```bash
brivo video speaker delete --name 'My Speaker'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the speaker: My Speaker (1006cefc)
```

**Error Output Example:**

```text
error: unable to delete the speaker: not found (status: 404)
```

---

### addtag

The `speaker addtag` command allows you to add tags to speakers.
It can accept multiple tags, you can use selectors (like `--id`, `--tag`, `--site`, etc.) to target specific speakers.

#### Usage:

```
brivo video speaker addtag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be added to the speakers.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridge names.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `--id [id1, id2]`
  Filter by speaker IDs (use '\*' to apply to all speakers).
- `--name [name1, name2]`
  Filter by speaker names.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status1, status2]`
  Filter by speaker status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# add tags 'newtag, testtag' to speaker with id '100b69e9'
brivo video speaker addtag 'newtag, testtag' --id '100b69e9'

# add tag 'clitag' to all speakers
brivo video speaker addtag 'clitag' --id '*'

# add tag 'floortag' to speakers in site 'Eagle Eye Office' with status online
brivo video speaker addtag 'floortag' --site 'Eagle Eye Office' --status 'online'
```

#### Output

When running a `speaker addtag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"Speaker Id","Speaker Name","Speaker Tags","Is Successful","Error Reason"
"100b69e9","EN-SDUH-001a","newtag, testtag","yes",""
```

**Error Output Example:**

```csv
"Speaker Id","Speaker Name","Speaker Tags","Is Successful","Error Reason"
"100b69e9","EN-SDUH-001a","newtag, testtag","no","internal server error (response status: 500)"
```

---

### deletetag

The `speaker deletetag` command allows you to delete tags from selected speakers.
It can accept multiple tags, you can use selectors (like `--id`, `--tag`, `--site`, etc.) to target specific speakers.

#### Usage:

```
brivo video speaker deletetag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be deleted from the speakers.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridge names.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `--id [id1, id2]`
  Filter by speaker IDs (use '\*' to apply to all speakers).
- `--name [name1, name2]`
  Filter by speaker names.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status1, status2]`
  Filter by speaker status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# delete tags 'newtag, testtag' from speaker with id '100b69e9'
brivo video speaker deletetag 'newtag, testtag' --id '100b69e9'

# delete tag 'clitag' from all speakers
brivo video speaker deletetag 'clitag' --id '*'

# delete tag 'floortag' from speakers in site 'Eagle Eye Office' with status online
brivo video speaker deletetag 'floortag' --site 'Eagle Eye Office' --status 'online'
```

#### Output

When running a `speaker deletetag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"Speaker Id","Speaker Name","Speaker Tags","Is Successful","Error Reason"
"100b69e9","EN-SDUH-001a","remaining-tag","yes",""
```

**Error Output Example:**

```csv
"Speaker Id","Speaker Name","Speaker Tags","Is Successful","Error Reason"
"100b69e9","EN-SDUH-001a","newtag, testtag","no","internal server error (response status: 500)"
```

---

# alert - Manage Alerts

## NAME

`alert` - manage and interact with alerts.

## SYNOPSIS

```
brivo video alert [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `alert` command allows you to manage alerts and list all alerts.

## COMMANDS

### list

List alerts.

#### Usage:

```
brivo video alert list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. (supported values: name, id, alert-type).
- `-l, --long`
  Display alert details including id, alert type, device id, event type, event id, creator id, site id, account id, service rule id, bridge id.
- `-m, --machine-readable`
  Display details in machine-readable form.

#### Selectors:

- `--alert-name [name]`
  Filter by alert name.
- `--alert-type [type1, type2]`
  Filter by alert types. (Supported values: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, gunDetection, vehicleDetection, deviceStatus, eevaQuery, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, deviceIO, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay).
- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `-e, --end-time [end-time]`
  Filter by end time(default: current time).
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--maximum-priority [number]`
  Filter by maximum priority (supported values: 0-10).
- `--minimum-priority [number]`
  Filter by minimum priority (supported values: 0-10).
- `--origin [origin]`
  Filter by origin (supported values: vsp).
- `-s, --start-time [start-time]`
  Filter by start time (default: 1 hr before now).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

## EXAMPLES

- To list all alerts in CSV format with headers:

```bash
brivo video alert list --csv --header
```

#### Output

```csv
"timestamp","alert name","device name","category","site name","priority","meta"
"2025-10-18T04:51:17.981+00:00","Motion In Region Detection Alert","CPPLUS - LPR Camera 10","video","Eagle Eye India 1","9","-"
"2025-10-18T04:51:17.756+00:00","Vehicle Detection Alert","CPPLUS - LPR Camera 9.1.1","video","Lakshmi test site 595","9","vehicleColor: gray; bodyType: car"
```

- To list all alerts for a specific alert type with headers in machine-readable form and in CSV format:

```bash
brivo video alert list --alert-type 'personDetection' --header --csv -m
```

#### Output

```csv
"id","alert type","device id","category","event type","event id","created timestamp","creator id","site id","account id","service rule id","bridge id"
"c4c060d0-aa6b-11f0-91c9-9bd277816f28","een.personDetectionAlert.v1","1001760c","video","een.personDetectionEvent.v1","00052029-9878055a-6cb99440-fcba-4129-bd8d-de3f11606680","2025-10-16T08:40:40.695+00:00","een.events","","00052029","79480fd9-7dcb-4e1f-bee8-21289a56dd78","10035b4a"
"c4c060d0-aa6b-11f0-be8c-934bbe680362","een.personDetectionAlert.v1","1001760c","video","een.personDetectionEvent.v1","00052029-9878055a-6cb99440-fcba-4129-bd8d-de3f11606680","2025-10-16T08:40:40.697+00:00","een.events","","00052029","ecf7d429-c480-4d08-9ec3-c68906d7ce51","10035b4a"
```

- To list all alerts for camera esn '1234' with headers in long list and in CSV format:

```bash
brivo video alert list --esn '1234' --header -l --csv
```

#### Output

```csv
"timestamp","alert name","device name","category","site name","priority","meta","id","alert type","device id","event type","event id","created timestamp","creator id","site id","account id","service rule id","bridge id"
"2025-10-18T04:53:19.218+00:00","Person Detection Alert","Wiktoria regression 140525","video","Eagle Eye India 1","9","-","5dbc0d20-abde-11f0-a3e8-f48363476040","een.personDetectionAlert.v1","100276a7","een.personDetectionEvent.v1","00052029-4ca52bb6-31653c1f-b397-48e1-bb00-1040cdc90728","2025-10-18T04:53:21.546+00:00","een.events","5acd0dd1-05a0-4d75-a14b-30e0f4083c70","00052029","79480fd9-7dcb-4e1f-bee8-21289a56dd78","10068caa"
"2025-10-18T04:53:19.218+00:00","Person Detection Alert","Wiktoria regression 140525","video","Eagle Eye India 1","10","-","5dbc0d20-abde-11f0-bf4c-67f1212ca612","een.personDetectionAlert.v1","100276a7","een.personDetectionEvent.v1","00052029-4ca52bb6-31653c1f-b397-48e1-bb00-1040cdc90728","2025-10-18T04:53:21.546+00:00","een.events","5acd0dd1-05a0-4d75-a14b-30e0f4083c70","00052029","1b8ded4e-7d71-4466-bb0e-c7146725f72d","10068caa"
```

---

# notification - Manage Notifications

## NAME

`notification` - manage and interact with notifications.

## SYNOPSIS

```
brivo video notification [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `notification` command allows you to manage notifications and list all notifications.

## COMMANDS

### list

List notifications.

#### Usage:

```
brivo video notification list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. Supported values: id, alert-type.
- `-l, --long`
  Display details of notifications, including id, alert type, alert id, user id, device id, validation status, account id, bridge id.
- `-m, --machine-readable`
  Display details in machine-readable form.

#### Selectors:

- `--alert-id [alert id]`
  Filter by alert id.
- `--alert-type [alert type]`
  Filter by alert type (supported values: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, gunDetection, vehicleDetection, deviceStatus, eevaQuery, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, deviceIO, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay).
- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--category [category]`
  Filter by category (values: health, video, operational, audit, job, security, sharing).
- `--max-count [max-count]`
  Filter by maximum number of notifications to display (default: 25).
- `-e, --end-time [end-time]`
  Filter by end time.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--notification-status [status]`
  Filter by notification status (supported values: pending, bounced, dropped, deferred, delivered, sent, outsideUsersSchedule, notificationsDisabled, noNotificationActions, sendingFailed, throttled, unableToGetSettings).
- `-s, --start-time [start-time]`
  Filter by start time.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.
- `--user-id [user id]`
  Filter by user id.
- `--user-name [user name]`
  Filter by user name.

## EXAMPLES

- To list all notifications details in CSV format:

```bash
brivo video notification list --csv
```

#### Output

```csv
"2025-10-20T11:23:27.215+00:00","sent","video","LPR Camera 9","push","plateNumber: WDP7651; direction: exit; plateRegion: "
"2025-10-20T11:23:24.464+00:00","sent","video","EN-CDUB-011a-3","email","-"
```

- To list all notifications for a specific alert type with headers in machine-readable form and in CSV format:

```bash
brivo video notification list --alert-type 'personDetection' --header --csv -m
```

#### Output

```csv
"id","alert type","alert id","category","user id","device id","validation status","account id","bridge id"
"79c23600-ada7-11f0-8ebd-e0e85d966211","een.personDetectionAlert.v1","79c23600-ada7-11f0-a3df-cb64ccbffc9a","video","ca0edebd","100954c1","","00052029","1007fda2"
"6c2f2ca0-ada7-11f0-8e48-2c6fa5757c96","een.personDetectionAlert.v1","6c2f2ca0-ada7-11f0-b351-f8eb60f88180","video","ca0edebd","100c16ad","","00052029","1007fda2"
```

- To list all notifications for category video with headers in long list and in CSV format:

```bash
brivo video notification list --category 'video' -l --header --csv
```

#### Output

```csv
"timestamp","notification status","category","device name","notification actions","meta","id","alert type","alert id","user id","device id","validation status","account id","bridge id"
"2025-10-20T11:25:44.961+00:00","sent","video","CAMLAN Camera 1","email","-","84eacf10-ada7-11f0-b3f5-2db1a68e5554","een.personDetectionAlert.v1","84eacf10-ada7-11f0-8388-895efa10aa36","ca0edebd","10017523","","00052029","1007a214"
"2025-10-20T11:25:44.961+00:00","sent","video","CAMLAN Camera 1","email","-","84eacf10-ada7-11f0-8f64-dee519634509","een.personDetectionAlert.v1","84eacf10-ada7-11f0-a7ed-6aa9649f93ad","ca0edebd","10017523","","00052029","1007a214"
```

---

# multicamera - Manage Multi Headed Cameras

## NAME

`multicamera` - Manage multi headed camera settings and operations

## SYNOPSIS

```
brivo video multicamera [command] [options]
```

## COMMANDS

### list

List all multi headed cameras.

#### Usage:

```
brivo video multicamera list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: esn, camera, bridge-esn, bridge, site, siteid, status, tag).
- `-l, --long`
  Display details of multi headed cameras, including name, id, bridge id, bridge name, status, site name, site id, timezone, guid, tags, ip address, mac address.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `--esn [esn1, esn2]`
  Filter by multi headed camera esns.
- `--name [name1, name2]`
  Filter by multi headed camera names.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by multi headed camera status.

#### Example

To list all multi headed cameras with specific fields in CSV format (with headers):

```bash
brivo video multicamera list --include 'esn,camera,bridge-esn,bridge,site,siteid,status,tag' --header --csv
```

#### Output

```csv
"multicamera id","multicamera name","bridge id","bridge name","site id","site name","status","tags"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","10055c51","620 Enterprise Edition - Box 1","0f8aedc1-af82-4950-97e5-8c154668c961","Eagle Eye Office","bridgeOffline",""
"100c792a","Encoder EN-ECMF-001","100b7102","301 - EN-ECMF-001 - ENCODER","0f8aedc1-af82-4950-97e5-8c154668c961","Eagle Eye Office","online",""
```

### delete

Delete a multi headed camera.

#### Usage:

```
brivo video multicamera delete [options] [general options]
```

#### Options:

- `--esn [esn]`
  Specify ESN of the multi headed camera to delete.
- `--name [name]`
  Specify name of the multi headed camera to delete.

#### EXAMPLES

- To delete a multi headed camera by ESN:

```bash
brivo video multicamera delete --esn '1007b4fb'
```

- To delete a multi headed camera by name:

```bash
brivo video multicamera delete --name 'My Multi Camera'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the multi headed camera: My Multi Camera (1007b4fb)
```

**Error Output Example:**

```text
error: unable to delete the multi headed camera: the resource was not found (status: 404)
```

---

### addtag

The `multicamera addtag` command allows you to add tags to multi headed cameras.
It can accept multiple tags, you can use selectors (like `--bridge-esn`, `--site`, etc.) to target specific multi headed cameras.

#### Usage:

```
brivo video multicamera addtag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be added to the multi headed cameras.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `--esn [esn1, esn2]`
  Filter by multi headed camera esns (use `*` to apply to all multi headed cameras).
- `--name [name1, name2]`
  Filter by multi headed camera names.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by multi headed camera status.

#### EXAMPLES

```bash
# add tags 'newtag, testtag' to multi headed cameras with bridge esn '1234'
brivo video multicamera addtag 'new tag, test' --bridge-esn '1234'

# add tag 'clitag' to multi headed cameras with esn '1007a8fd, 100de89f'
brivo video multicamera addtag 'clitag' --esn '1007a8fd, 100de89f'

# add tag 'clitag' to all multi headed cameras
brivo video multicamera addtag 'clitag' --esn '*'

# add tag 'clitag' to multi headed cameras in site 'Eagle Eye India 1' with status online
brivo video multicamera addtag 'clitag' --site 'Eagle Eye India 1' --status 'online'
```

#### Output

When running a `multicamera addtag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"multicamera id","multicamera name","multicamera tags","is successful","error reason"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","newtag, testtag","yes","-"
```

**Error Output Example:**

```csv
"multicamera id","multicamera name","multicamera tags","is successful","error reason"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","","no","Not Found (response status: unknown)"
```

---

### deletetag

The `multicamera deletetag` command allows you to delete tags from selected multi headed cameras.
It can accept multiple tags, you can use selectors (like `--bridge-esn`, `--site`, etc.) to target specific multi headed cameras.

#### Usage:

```
brivo video multicamera deletetag <tags> [options] [selectors] [general options]
```

#### Argument:

- `<tags>`
  Tags to be deleted from the multi headed cameras.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `--esn [esn1, esn2]`
  Filter by multi headed camera esns (use `*` to apply to all multi headed cameras).
- `--name [name1, name2]`
  Filter by multi headed camera names.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by multi headed camera status.

#### EXAMPLES

```bash
# delete tags 'new tag, test' from multi headed cameras with bridge esn '1234' and output in csv format with header
brivo video multicamera deletetag 'new tag, test' --bridge-esn '1234' --csv --header

# delete tag 'clitag' from multi headed cameras with esn '1007a8fd, 100de89f'
brivo video multicamera deletetag 'clitag' --esn '1007a8fd, 100de89f'

# delete tag 'clitag' from all multi headed cameras
brivo video multicamera deletetag 'clitag' --esn '*'

# delete tag 'clitag' from multi headed cameras in site 'Eagle Eye India 1' with status online
brivo video multicamera deletetag 'clitag' --site 'Eagle Eye India 1' --status 'online'
```

#### Output

When running a `multicamera deletetag` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
"multicamera id","multicamera name","multicamera tags","is successful","error reason"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","","yes","-"
```

**Error Output Example:**

```csv
"multicamera id","multicamera name","multicamera tags","is successful","error reason"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","newtag, testtag","no","Not Found (response status: unknown)"
```

---

### set

Edit multi headed camera settings.

#### DESCRIPTION

The `multicamera set` command allows you to update a specific setting for one or more multi headed cameras.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--esn`, `--name`, `--site`, etc.) to target specific multi headed cameras.

#### Usage:

```
brivo video multicamera set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `multicamera-name <multicamera-name>`
  Set the multi headed camera name.
- `site-name <site-name>`
  Set the multi headed camera site name.

#### Common Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `--esn [esn1, esn2]`
  Filter by multicamera esns (use `*` to apply to all multicameras).
- `--name [name1, name2]`
  Filter by multicamera names.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by multi camera status.

#### EXAMPLES

```bash
# Set multicamera name for a specific multicamera
brivo video multicamera set multicamera-name 'New Camera Name' --esn '1007b4fb'

# Set multicamera name for all multicameras in a site
brivo video multicamera set multicamera-name 'New Camera Name' --site 'Eagle Eye Office'

# Set site for a specific multicamera and save as CSV
brivo video multicamera set site-name 'Eagle Eye India 1' --esn '1007b4fb' --csv -f update-multicamera-site.csv

# Set site for all multicameras
brivo video multicamera set site-name 'Eagle Eye Office' --esn '*'

# Set site for multicameras filtered by bridge esn
brivo video multicamera set site-name 'Eagle Eye Office' --bridge-esn '10055c51'
```

#### Output

When running a `multicamera set` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
Updated multicamera for 1/1 multicamera

"multicamera id","multicamera name","multicamera status","is successful"
"1007b4fb","New Camera Name","online","yes"
```

**Error Output Example:**

```csv
Updated multicamera for 0/1 multicamera

"multicamera id","multicamera name","multicamera status","is successful","error reason"
"1007b4fb","Camera 47 - i-PRO WV-S8574L","bridgeOffline","no","Internal Server Error (response status: Unable to communicate with a device. Please try again later.)"
```

**Scripting/AI Usage Notes:**

- The first line indicates how many multicameras were updated successfully.
- The CSV output can be parsed to check the `"is successful"` column for `"yes"` or `"no"`.
- If an error occurs, the `"error reason"` column will contain the error message.
- This format is ideal for automation: scripts can check for `"yes"`/`"no"` and handle errors accordingly.

---

# event - Manage Events

## NAME

`event` - manage and interact with events.

## SYNOPSIS

```
brivo video event [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `event` command allows you to manage events and list all events.

## COMMANDS

### list

List all events.

#### Usage:

```
brivo video event list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. Supported values: id, event-type.
- `-l, --long`
  Display event details including device type, id, event type, device id, event id, end time, start time, meta, creator id.
- `-m, --machine-readable`
  Display details in machine-readable form.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `-e, --end-time [end-time]`
  Filter by end time (default: current time).
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--event-type [type1, type2]`
  Filter by event types (supported values: intrusionDetection, loitering, motionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, vehicleDetection, deviceStatus, gunDetection, eevaQuery, lprPlateRead, deviceCreation, posTransaction, motionRegionDetection, deviceIO, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay).
- `-s, --start-time [start-time]`
  Filter by start time (default: 1 hr before now).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

## EXAMPLES

- To list all events with headers in CSV format:

```bash
brivo video event list --csv --header
```

```csv
"id","event type","start time","end time","meta"
"camera","2025-10-27T04:48:13.253+00:00","2025-10-27T04:48:13.253+00:00","BodyTypeConfidence: 44.9%; BodyType: car;"
"camera","2025-10-27T04:48:11.261+00:00","2025-10-27T04:48:11.261+00:00","BodyTypeConfidence: 49.8%; BodyType: car;"
```

- To list all events for a specific event type with headers in CSV format:

```bash
brivo video event list --event-type 'vehicleDetection' --header --csv
```

#### Output

```csv
"device type","start time","end time","meta"
"camera","2025-10-27T05:45:38.618+00:00","2025-10-27T05:45:38.618+00:00","BodyTypeConfidence: 82.5%; BodyType: motorbike;"
"camera","2025-10-27T05:45:18.620+00:00","2025-10-27T05:45:18.620+00:00","BodyTypeConfidence: 44.9%; BodyType: van;"
```

- To list all events with long list in CSV format:

```bash
brivo video event list --header --long --csv
```

#### Output

```csv
"id","event type","start time","end time","meta","device id","device type","creator id",
camera       2025-10-27T05:27:51.010+00:00  2025-10-27T05:27:51.010+00:00  -                                                00052029-032d57e9-5d58d553-21ca-4b15-88a4-24464115c517  een.personDetectionEvent.v1          100954c1   een.analytics.v1
camera       2025-10-27T05:27:51.010+00:00  2025-10-27T05:27:51.010+00:00  BodyTypeConfidence: 69.1%; BodyType: motorbike;  00052029-032d57e9-70fecbe7-c37f-42a9-aca4-4831ee531eeb  een.vehicleDetectionEvent.v1         100954c1   een.analytics.v1
```

---

# rule - Manage Rules

## NAME

`rule` - manage and interact with rules.

## SYNOPSIS

```
brivo video rule [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `rule` command allows you to manage rule and list all rules.

## COMMANDS

### list

List all rules.

#### Usage:

```
brivo video rule list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result. By default headers will be hidden.
- `--include [value1, value2]`
  Display associated items. Supported values: name, id, rule-type, insights, actions.
- `-l, --long`
  Display details of rules, including actions, insights, id, device id, created timestamp, creator id, account id.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--disabled`
  Filter by disabled.
- `--enabled`
  Filter by enabled.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--id [id1, id2]`
  Filter by rule ids.
- `--maximum-priority [number]`
  Filter by maximum priority (supported values: 0-10).
- `--max-count [max-count]`
  Filter by maximum number of rules to display.
- `--minimum-priority [number]`
  Filter by minimum priority (supported values: 0-10).
- `--name [name]`
  Filter by rule name.
- `--rule-type [rule type]`
  Filter by rule type (supported values: intrusionDetection, loitering, motionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, vehicleDetection, deviceStatus, gunDetection, eevaQuery, lprPlateRead, deviceCreation, posTransaction, motionRegionDetection, deviceIO, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay).
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by cameras status.
- `-t, --tag [tag1, tag2]`
  Filter based on tags.

## EXAMPLES

- To list all rules in CSV format with headers:

```bash
brivo video rule list --csv --header
```

#### Output

```csv
"name","rule type","priority","devices","status"
"DrewTestMotion sdd","motionDetection","9","1","disable"
"Swathi_VehicleDetection_Rule001","vehicleDetection","9","6","disable"
```

- To list all rule for a specific rule type and enabled true with headers in CSV format:

```bash
brivo video rule list --rule-type 'motionDetection' --enabled --header --csv
```

#### Output

```csv
"name","rule type","priority","devices","status"
"danny test","motionDetection","9","1","enable"
"wiktoria rule test 1.10.2025 no 2","motionDetection","9","3","enable"
```

- To list the first 10 rules in CSV format with headers:

```bash
brivo video rule list --max-count 10 --csv --header
```

#### Output

```csv
"name","rule type","priority","devices","status"
"DrewTestMotion sdd","motionDetection","9","1","disable"
"Swathi_VehicleDetection_Rule001","vehicleDetection","9","6","disable"
```

- To list all rule for camera bridge esn '1234' with headers in long list and in CSV format:

```bash
brivo video rule list --esn '1234' --header -l --csv
```

#### Output

```csv
"name","rule type","priority","devices","status","actions","insights","id","device id","created timestamp","creator id","account id"
"DrewTestMotion sdd","motionDetection","9","1","disable","","lastEvent: 2025-10-06T16:24:51.611+00:00; countToday: 0; countLast7Days: 0","81c604fb-6d0e-4750-bf8d-5c6b65ebba0a","camera:1234","2024-12-10T18:10:19.978+00:00","een.events","00159662"
"Wiktoria Intrusion Zapier test","intrusionDetection","9","All Devices","disable","zapier: Wiktoria Zapier test","lastEvent: -; countToday: 0; countLast7Days: 0","4c4c18bd-32a3-436a-ba3f-64c1f6689353","camera:*","2025-05-05T09:45:28.782+00:00","een.events","00159662"
```

### delete

Delete a rule from the rule list.

#### Usage:

```
brivo video rule delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify ID of the rule to delete.
- `--name [name]`
  Specify name of the rule to delete.

#### EXAMPLES

- To delete a rule by id:

```bash
brivo video rule delete --id '42d4b2f6-1aeb-4e21-84d8-1a7c46818fc4'
```

- To delete a rule by name:

```bash
brivo video rule delete --name 'My Rule'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the rule: My Rule (42d4b2f6-1aeb-4e21-84d8-1a7c46818fc4)
```

**Error Output Example:**

```text
error: unable to delete the rule: rule with 42d4b2f6-1aeb-4e21-84d8-1a7c46818fc4 not found (status: 404)
```

---

### add

Add a rule.

#### DESCRIPTION

The `rule add` command allows you to add a specific rule with action.
You can specify the rule type and give the options needed.

#### Usage:

```
brivo video rule add [rule type] [options] [general options]
```

## Rule Type

### allowedvehicle

Add allowed vehicle rule.

#### Usage:

```
brivo video rule add allowedvehicle [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.
- `--target-type [target type]`
  Specify target type (supported values: vehicleList, plate).

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--plate [plate]`
  Specify license plate number.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.

### countoflicenseplate

Add count of license plate rule.

#### Usage:

```
brivo video rule add countoflicenseplate [options] [general options]
```

#### Required Options:

- `--count [count]`
  Specify count.
- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--duration [duration]`
  Specify duration in minutes (default to 5 minutes).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--rule-value [value]`
  Specify rule value (supported values: greaterThan, lessThan).
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### crowdformation

Add crowd formation rule.

#### Usage:

```
brivo video rule add crowdformation [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### deniedvehicle

Add denied vehicle rule.

#### Usage:

```
brivo video rule add deniedvehicle [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.
- `--target-type [target type]`
  Specify target type (supported values: vehicleList, plate).

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--plate [plate]`
  Specify license plate number.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.

### devicestatus

Add device status rule.

#### Usage:

```
brivo video rule add devicestatus [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--device-type [type]`
  Specify device type (supported values: camera, speaker).
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--device-id [id1, id2]`
  Specify device ids.
- `--device-name [name1, name2]`
  Specify device names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### eevaevent

Add eeva event rule.

#### Usage:

```
brivo video rule add eevaevent [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### fireandsmokedetection

Add fire and smoke detection rule.

#### Usage:

```
brivo video rule add fireandsmokedetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### gundetection

Add gun detection rule.

#### Usage:

```
brivo video rule add gundetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### hotlistvehicle

Add hotlist vehicle rule.

#### Usage:

```
brivo video rule add hotlistvehicle [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.
- `--target-type [target type]`
  Specify target type (supported values: vehicleList, plate).

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--plate [plate]`
  Specify license plate number.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist]`
  Specify vehiclelist name.

### inputtriggered

Add input triggered rule.

#### Usage:

```
brivo video rule add inputtriggered [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--device-type [type]`
  Specify device type (supported values: camera, speaker).
- `--input-port [port1, port2]`
  Specify input port.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--device-id [id1, id2]`
  Specify device ids.
- `--device-name [name1, name2]`
  Specify device names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### intrusiondetection

Add intrusion detection rule.

#### Usage:

```
brivo video rule add intrusiondetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### tamperdetection

Add tamper detection rule.

#### Usage:

```
brivo video rule add tamperdetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### loitering

Add loitering rule.

#### Usage:

```
brivo video rule add loitering [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### measurementthresholdstatus

Add measurement threshold status rule.

#### Usage:

```
brivo video rule add measurementthresholdstatus [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--measurement-id [id1, id2]`
  Specify measurement ids.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### motiondetection

Add motion detection rule.

#### Usage:

```
brivo video rule add motiondetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### motionregiondetection

Add motion region detection rule.

#### Usage:

```
brivo video rule add motionregiondetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### objectlinecross

Add object line cross rule.

#### Usage:

```
brivo video rule add objectlinecross [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### overstay

Add overstay rule.

#### Usage:

```
brivo video rule add overstay [options] [general options]
```

#### Required Options:

- `--alert-time [HH:MM]`
  Specify alert time (supported format: HH:MM, 24-hour).
- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.
- `--target-type [target type]`
  Specify target type (supported values: vehicleList, plate, anyPlateExcept, allPlates).

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--exemption-vehiclelist-id [exemption vehiclelist id]`
  Specify exemption vehiclelist id.
- `--exemption-vehiclelist-name [exemption vehiclelist name]`
  Specify exemption vehiclelist name.
- `--notes [notes]`
  Specify notes.
- `--plate [plate]`
  Specify license plate number.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.

### persondetection

Add person detection rule.

#### Usage:

```
brivo video rule add persondetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### ppeviolation

Add ppe violation rule.

#### Usage:

```
brivo video rule add ppeviolation [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### slipandfall

Add slip and fall rule.

#### Usage:

```
brivo video rule add slipandfall [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### thermalthresholdcrossed

Add thermal threshold crossed rule.

#### Usage:

```
brivo video rule add thermalthresholdcrossed [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### unregisteredvehicle

Add unregistered vehicle rule.

#### Usage:

```
brivo video rule add unregisteredvehicle [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.

### vehicledetection

Add vehicle detection rule.

#### Usage:

```
brivo video rule add vehicledetection [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

### watchvehicle

Add watch vehicle rule.

#### Usage:

```
brivo video rule add watchvehicle [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.
- `--target-type [target type]`
  Specify target type (supported values: vehicleList, plate, anyPlateExcept).

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [action1, action2]`
  Specify action names.
- `--destination-camera [camera1, camera2]`
  Specify destination camera names.
- `--destination-esn [esn1, esn2]`
  Specify destination camera esns.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--duration [duration]`
  Specify duration in minutes (default to 5 minutes).
- `--exemption-vehiclelist-id [exemption vehiclelist id]`
  Specify exemption vehiclelist id.
- `--exemption-vehiclelist-name [exemption vehiclelist name]`
  Specify exemption vehiclelist name.
- `--notes [notes]`
  Specify notes.
- `--origin-camera [camera1, camera2]`
  Specify origin camera names.
- `--origin-esn [esn1, esn2]`
  Specify origin camera esns.
- `--plate [plate]`
  Specify license plate number.
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.

### wrongway

Add wrong way rule.

#### Usage:

```
brivo video rule add wrongway [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify rule name.
- `--priority [priority]`
  Specify priority.

#### Options:

- `--action-id [id1, id2]`
  Specify action ids.
- `--action-name [name1, name2]`
  Specify action names.
- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the rule status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

#### EXAMPLES

- To add rule for eevaevent with name 'name', priority 5, schedule work hours, for specified cameras with specified actions:

```bash
brivo video rule add eevaevent --name 'evaa rule' --priority '5' --schedule 'workHours' --camera 'FFserver-Test testing  ' --esn '10037500' --action-name 'R2' --action-id 'e9a6a541-6cdf-4f3c-a0e4-410478f51595'
```

#### Output

**Successful Output Example:**

```text
successfully added rule with action: (id: f169315d-a76c-4f2f-9924-5958cc74e44b)
```

**Error Output Example:**

```text
unable to add rule: same rule already exists (status: 409)
```

---

### set

Update rules matching the given selectors.

#### DESCRIPTION

The `rule set` command allows you to update a specific field for one or more rules at once.
You can specify the field to change as `<parameter>`, and the new value as `<value>`.
Use selectors (like `--rule-type`, `--camera`, `--enabled`, etc.) to target specific rules — every rule
matched by the selectors is updated, and a summary table reports the outcome for each one, so a single
invocation can update many rules at the same time.

Most parameters only apply to certain rule types (noted below as "supported by"). If a matched rule's
type doesn't support the parameter being set, that rule is reported as failed in the output with the
reason, while every other matched rule is still updated.

#### Usage:

```
brivo video rule set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `action-id <id1, id2>`
  Set action ids (supported by: all types).
- `action-name <name1, name2>`
  Set action names (supported by: all types).
- `alert-time <HH:MM>`
  Set the alert time (24-hour) (supported by: overstay).
- `camera <camera1, camera2>`
  Set camera names (supported by: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, thermalThresholdCrossed, vehicleDetection, personDetection, eevaQuery, gunDetection, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, allowedVehicle, deniedVehicle, countOfLicensePlate, unregisteredVehicle, hotlistVehicle, wrongWay, overstay).
- `count <count>`
  Set the count (supported by: countOfLicensePlate).
- `destination-camera <camera1, camera2>`
  Set destination camera names (supported by: watchVehicle).
- `destination-esn <esn1, esn2>`
  Set destination camera esns (supported by: watchVehicle).
- `device-id <id1, id2>`
  Set device ids (supported by: inputTriggered, deviceStatus).
- `device-name <name1, name2>`
  Set device names (supported by: inputTriggered, deviceStatus).
- `device-type <type>`
  Set the device type (supported values: camera, speaker) (supported by: inputTriggered, deviceStatus).
- `duration <duration>`
  Set the duration in minutes (supported by: watchVehicle, countOfLicensePlate).
- `esn <esn1, esn2>`
  Set camera esns (supported by: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, thermalThresholdCrossed, vehicleDetection, personDetection, eevaQuery, gunDetection, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, allowedVehicle, deniedVehicle, countOfLicensePlate, unregisteredVehicle, hotlistVehicle, wrongWay, overstay).
- `exemption-vehiclelist-id <exemption vehiclelist id>`
  Set the exemption vehiclelist id and switch the target type to anyPlateExcept (supported by: watchVehicle, overstay).
- `exemption-vehiclelist-name <exemption vehiclelist name>`
  Set the exemption vehiclelist name and switch the target type to anyPlateExcept (supported by: watchVehicle, overstay).
- `input-port <port1, port2>`
  Set input ports (supported by: inputTriggered).
- `measurement-id <id1, id2>`
  Set measurement ids (supported by: measurementThresholdStatus).
- `name <name>`
  Set the rule name (supported by: all types).
- `notes <notes>`
  Set the rule notes (supported by: all types).
- `origin-camera <camera1, camera2>`
  Set origin camera names (supported by: watchVehicle).
- `origin-esn <esn1, esn2>`
  Set origin camera esns (supported by: watchVehicle).
- `plate <plate>`
  Set the license plate number and switch the target type to plate. Use `*` to switch the target type to allPlates (overstay only) (supported by: allowedVehicle, deniedVehicle, hotlistVehicle, watchVehicle, overstay).
- `priority <priority>`
  Set the rule priority (supported by: all types).
- `rule-type <rule-type>`
  Change the rule type (supported values: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, gunDetection, vehicleDetection, deviceStatus, eevaQuery, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, deviceIO, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay) (supported by: all types).
- `rule-value <value>`
  Set the rule value (supported values: greaterThan, lessThan) (supported by: countOfLicensePlate).
- `schedule <schedule>`
  Set the schedule (supported values: workHours, nonWorkHours, fullHours) (supported by: intrusionDetection, loitering, motionDetection, motionRegionDetection, objectLineCross, thermalThresholdCrossed, vehicleDetection, personDetection, eevaQuery, gunDetection, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, allowedVehicle, deniedVehicle, countOfLicensePlate, unregisteredVehicle, hotlistVehicle, wrongWay, overstay, measurementThresholdStatus, inputTriggered, deviceStatus, deviceIO).
- `status`
  Set the rule status to enabled or disabled (supported by: all types). Takes no value — use `--enable`/`--disable`.
- `vehiclelist-id <vehiclelist id>`
  Set the vehiclelist id and switch the target type to vehicleList (supported by: allowedVehicle, deniedVehicle, hotlistVehicle, watchVehicle, unregisteredVehicle, overstay).
- `vehiclelist-name <vehiclelist name>`
  Set the vehiclelist name and switch the target type to vehicleList (supported by: allowedVehicle, deniedVehicle, hotlistVehicle, watchVehicle, unregisteredVehicle, overstay).

#### `rule set status` Options:

- `--enable`
  Enable the rule.
- `--disable`
  Disable the rule.

#### `rule set rule-type` Options:

These let you supply the fields a destination type requires in the same command as the type change.

- `--plate [plate]`
  Specify license plate number (use '\*' to apply to all plates, overstay only).
- `--vehiclelist-id [vehiclelist id]`
  Specify vehiclelist id.
- `--vehiclelist-name [vehiclelist name]`
  Specify vehiclelist name.
- `--exemption-vehiclelist-id [exemption vehiclelist id]`
  Specify exemption vehiclelist id.
- `--exemption-vehiclelist-name [exemption vehiclelist name]`
  Specify exemption vehiclelist name.
- `--origin-esn [esn1, esn2]`
  Specify origin camera esns.
- `--origin-camera [camera1, camera2]`
  Specify origin camera names.
- `--destination-esn [esn1, esn2]`
  Specify destination camera esns.
- `--destination-camera [camera1, camera2]`
  Specify destination camera names.
- `--duration [duration]`
  Specify duration in minutes (default to 5 minutes).
- `--count [count]`
  Specify count.
- `--rule-value [value]`
  Specify rule value (supported values: greaterThan, lessThan).
- `--input-port [port1, port2]`
  Specify input ports.
- `--alert-time [HH:MM]`
  Specify alert time (supported format: HH:MM, 24-hour) (required for overstay).
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours) (defaults to 24 hours).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--disabled`
  Filter by disabled.
- `--enabled`
  Filter by enabled.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--id [id1, id2]`
  Filter by rule ids (use '\*' to apply to all rules).
- `--maximum-priority [number]`
  Filter by maximum priority (supported values: 0-10).
- `--minimum-priority [number]`
  Filter by minimum priority (supported values: 0-10).
- `--name [name]`
  Filter by rule name.
- `--rule-type [rule type]`
  Filter by rule type (supported values: intrusionDetection, loitering, motionDetection, objectLineCross, personDetection, measurementThresholdStatus, tampering, vehicleDetection, deviceStatus, gunDetection, eevaQuery, lprPlateRead, deviceCreation, posTransaction, motionRegionDetection, deviceIO, hotlistVehicle, watchVehicle, allowedVehicle, countOfLicensePlate, deniedVehicle, unregisteredVehicle, thermalThresholdCrossed, inputTriggered, wrongWay, slipAndFall, crowdFormation, ppeViolation, fireAndSmokeDetection, overstay). On the `rule-type` parameter, this filters by the rule's _current_ type, separate from the new type value being set.
- `--site [site1, site2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by cameras status.
- `-t, --tag [tag1, tag2]`
  Filter based on tags.

At least one selector must be provided.

#### EXAMPLES

```bash
# Rename a rule
brivo video rule set name 'new unregistered test' --rule-type unregisteredVehicle

# Update priority for every rule of a given type
brivo video rule set priority 5 --rule-type motionDetection

# Enable every disabled rule on a camera
brivo video rule set status --enable --camera 'Front Door'

# Disable every rule matching a tag and export the result to CSV
brivo video rule set status --disable --tag 'construction-site' --csv --header

# Update priority for every rule in the account
brivo video rule set priority 5 --id '*'

# Set the vehiclelist for allowed vehicle rules on a camera (this also switches the target type to vehicleList)
brivo video rule set vehiclelist-name 'Allowed Contractors' --rule-type allowedVehicle --camera 'Front Gate'

# Switch a rule's target type to plate (setting --plate implies target type plate)
brivo video rule set plate 'ABC-123' --camera 'Front Gate'

# Switch a watchVehicle rule's target type to anyPlateExcept via its exemption list
brivo video rule set exemption-vehiclelist-id 'excl-list-01' --rule-type watchVehicle --camera 'Front Gate'

# Change the device type for device status rules (no --rule-type selector available for this parameter)
brivo video rule set device-type speaker --camera 'Front Door'

# Convert a rule to watchVehicle, supplying every required field in one command
brivo video rule set rule-type watchVehicle --origin-camera 'Lot Entrance' --destination-camera 'Lot Exit' --vehiclelist-id 'staff-vehicles' --duration 10 --camera 'Front Gate'

# Convert a rule to countOfLicensePlate, supplying every required field in one command
brivo video rule set rule-type countOfLicensePlate --count 3 --rule-value greaterThan --duration 5 --camera 'Front Gate'

# Convert a rule to overstay, supplying every required field in one command
brivo video rule set rule-type overstay --plate '*' --alert-time '22:00' --camera 'Front Gate'

# Update the alert time on an existing overstay rule
brivo video rule set alert-time '23:30' --rule-type overstay --camera 'Front Gate'

# Widen an existing overstay rule's target type back to all plates
brivo video rule set plate '*' --rule-type overstay --camera 'Front Gate'

# Change type only for rules that are currently motionDetection (--rule-type here filters by current type)
brivo video rule set rule-type intrusionDetection --rule-type motionDetection --camera 'Front Gate'
```

#### Output

**Successful Output Example:**

```csv
updated rule for 1/1 rules

"rule id","rule name","is successful"
"4879606b-1b89-4c74-8080-25cbf93faffc","new unregistered test","yes"
```

**Partial Failure Output Example:**

```csv
updated rule for 1/2 rules

"rule id","rule name","is successful","error reason"
"4879606b-1b89-4c74-8080-25cbf93faffc","new unregistered test","yes",""
"81c604fb-6d0e-4750-bf8d-5c6b65ebba0a","DrewTestMotion sdd","no","invalid option for the rule type motionDetection. supported values: esn, camera, actionId, actionName, schedule (response status: unknown)"
```

#### NOTES:

- There is no standalone `target-type` parameter — it's inferred from whichever value you set: `plate` → plate (or, overstay only, `plate` set to `\*` → allPlates), `vehiclelist-id`/`vehiclelist-name` → vehicleList, and (watchVehicle/overstay only) `exemption-vehiclelist-id`/`exemption-vehiclelist-name` → anyPlateExcept. A matched rule's existing target type (and its plate/vehiclelist/exemption scoping) is left untouched unless one of these is set.
- `rule-type` accepts the options listed under "`rule set rule-type` Options" so a full type conversion (new type plus any fields it requires) can be done in one command. Its `--rule-type` selector filters by the rule's _current_ type, separate from the new type value you're setting.

---

# action - Manage Action

## NAME

`action` - manage and interact with actions.

## SYNOPSIS

```
brivo video action [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `action` command allows you to manage action and list all actions.

## COMMANDS

### list

List all actions.

#### Usage:

```
brivo video action list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  List details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  List details in CSV format in google sheet.
- `--header`
  Display column headers in the result. By default headers will be hidden.
- `--include [value1, value2]`
  Display associated items. (supported values: id, name, action-type, recipients-name).
- `-l, --long`
  Display action details including id, created timestamp, rearm seconds, max per hour, site url, email, port, user name, password, tls, duration, port id, device id.

#### Selectors:

- `--id [id1, id2]`
  Filter by action ids.
- `--name [name1, name2]`
  Filter by action names.
- `--action-type [type]`
  Filter by action types (supported values: immix, sentinel, notification, webhook, zapier, outputPort, smsMmsNotification, ebus, playAudioClip).

## EXAMPLES

- To list all action in CSV format with headers:

```bash
brivo video action list --csv --header
```

#### Output

```csv
"name","action type","recipients","status"
"Yen Test","notification","1","disable"
"Alert Shubham & Hari","notification","2","enable"
"Alert Hari","notification","1","enable"
```

- To list all action for a specific action type with headers in long list format:

```bash
brivo video action list --action-type 'zapier' --header --csv
```

#### Output

```csv
"name","action type","recipients","status","id","created timestamp","rearm seconds","max per hour"
"000 wiktoria action test","zapier","","disable","d1349bc4-96d0-4c6f-930f-edc870e2abbc","2024-12-18T11:08:26.887+00:00","",""
"Zapier wiktoria test","zapier","","disable","8371abcd-313d-4ee2-96ee-0c78da658a36","2025-02-12T14:13:47.300+00:00","",""
```

---

### add

Add actions.

#### DESCRIPTION

The `action add` command allows you to add a specific action.
You can specify the action type to add as `<parameter>`, and give the options.

#### Usage:

```
brivo video action add [action type] [options] [general options]
```

## Action Type

### ebus

Add ebus action.

#### Usage:

```
brivo video action add ebus [options] [general options]
```

#### Required Options:

- `--email [email]`
  Specify email address.
- `--name [name] `
  Specify action name.
- `--port [port]`
  Specify port id.
- `--url [url]`
  Specify url or ip address .

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--password [password]`
  Specify password.
- `--username [username]`
  Specify user name.

#### EXAMPLES

- To add action for ebus with name 'ebus test', email 'test@gmail.com', port 45 and url '112.111.2.1':

```bash
brivo video action add ebus --name 'ebus cli' --email 'test@gmail.com' --port '45' --url '112.111.2.1'
```

#### Output

**Successful Output Example:**

```text
ebus action added successfully (id: b2c25698-0d7d-4d37-b406-0c7b30e6dfef)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: port (status: 400)
```

### immix

Add immix action.

#### Usage:

```
brivo video action add immix [options] [general options]
```

#### Required Options:

- `--email [email]`
  Specify email address.
- `--name [name] `
  Specify action name.
- `--port [port]`
  Specify port id.
- `--url [url]`
  Specify url or ip address .

#### Options:

- `--bounding-box`
  Specify whether to enable bounding box.
- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--password [password]`
  Specify password.
- `--tls`
  Specify whether to enable tls.
- `--user-name [name]`
  Specify user name.

#### EXAMPLES

- To add action for immix with name 'immix test', email 'test@gmail.com', port 45, url 'https://.../' and username 'testuser' :

```bash
brivo video action add immix --name 'immix cli' --email 'test@gmail.com' --port '45' --url 'https://.***com/' --user-name 'testuser'
```

#### Output

**Successful Output Example:**

```text
immix action added successfully (id: b2c25698-0d7d-4d37-b406-0c7b30e6dfef)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: port (status: 400)
```

### notification

Add notification action.

#### Usage:

```
brivo video action add notification [options] [general options]
```

#### Required Options:

- `--name [name] `
  Specify action name.
- `--notification-type [type1, type2]`
  Specify notification types (supported values: email, push).

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--max-per-hour [max per hour]`
  Specify max per hour.
- `--notes [notes]`
  Specify notes.
- `--rearm [rearm]`
  Specify rearm in seconds.
- `--user-id [id1, id2]`
  Specify user ids.
- `--user-name [name1, name2]`
  Specify user names.

#### EXAMPLES

- To add action for notification with name 'notification test', notification type 'email,push', user id '1234':

```bash
brivo video action add notification --name 'notification cli' --notification-type 'email,push' --user-id 'ca08f'
```

#### Output

**Successful Output Example:**

```text
notification action added successfully (id: ae834f23-f70a-4adf-8f1f-6dc8dabec42f)
```

**Error Output Example:**

```text
failed to add action — users.0.id: ID must be 8 lowercase letters or digits. (status: 400)
```

### outputport

Add outputport action.

#### Usage:

```
brivo video action add outputport [options] [general options]
```

#### Required Options:

- `--device-id [device id]`
  Specify device id.
- `--duration [duration]`
  Specify duration in seconds.
- `--name [name] `
  Specify action name.
- `--port [port]`
  Specify port id.

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.

#### EXAMPLES

- To add action for outputport with name 'outputport test', device id '1234', port 'relay_1', duration 20:

```bash
brivo video action add outputport --device-id '1009f415' --port 'relay_1' --duration '20' --name 'outputport cli'
```

#### Output

**Successful Output Example:**

```text
outputPort action added successfully (id: 233e8083-b6a8-44b9-bd37-1ac2425d227c)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: portId (status: 400)
```

### playaudioclip

Add play speaker audio clip action.

#### Usage:

```
brivo video action add playaudioclip [options] [general options]
```

#### Required Options:

- `--name [name] `
  Specify action name.

#### Options:

- `--audio-id [audio id]`
  Specify audio clip id.
- `--audio-name [name]`
  Specify audio clip name.
- `--camera-esn [esn1, esn2]`
  Specify camera esns to play the audio.
- `--camera-name [name1, name2]`
  Specify camera names to play the audio.
- `--disable`
  Set the action status to disabled (enabled by default).
- `--include-device-from-event`
  Play the audio on the device that triggered the alert.
- `--include-devices-from-rule`
  Play the audio on the devices targeted by the triggering rule.
- `--notes [notes]`
  Specify notes.
- `--speaker-id [id1, id2]`
  Specify speaker ids to play the audio.
- `--speaker-name [name1, name2]`
  Specify speaker names to play the audio.

#### EXAMPLES

- To add action for playaudioclip with name 'play clip test', audio id '3f2504e0-4f89-41d3-9a0c-0305e82c3301':

```bash
brivo video action add playaudioclip --name 'play clip test' --audio-id '3f2504e0-4f89-41d3-9a0c-0305e82c3301'
```

- To play the audio on specific cameras and speakers, and on the devices targeted by the triggering rule:

```bash
brivo video action add playaudioclip --name 'play clip test' --audio-name 'door chime' --camera-esn '1001abcd' --speaker-name 'lobby speaker' --include-devices-from-rule
```

#### Output

**Successful Output Example:**

```text
playAudioClip action added successfully (id: 233e8083-b6a8-44b9-bd37-1ac2425d227c)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: speakerAudioClipId (status: 400)
```

**Note:** Cameras given with `--camera-esn` or `--camera-name` must be paired with a speaker. Otherwise the action is not added and the cameras that were not found or have no speaker are listed in the error.

### sentinel

Add monitor computer system-sentinel action.

#### Usage:

```
brivo video action add sentinel [options] [general options]
```

#### Required Options:

- `--name [name] `
  Specify action name.
- `--url [url]`
  Specify url.

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.

#### EXAMPLES

- To add action for sentinel with name 'sentinel test', url 'https://\*\*\*.com/':

```bash
brivo video action add sentinel --url 'https://***.com/' --name 'sentinel test'
```

#### Output

**Successful Output Example:**

```
sentinel action added successfully (id: 0263e5d6-d76a-4613-931e-4e8f8fa9f6bd)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: url (status: 400)
```

### smsmms

Add SMS/MMS notification action.

#### Usage:

```
brivo video action add smsmms [options] [general options]
```

#### Required Options:

- `--name [name] `
  Specify action name.

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.
- `--user-id [id1, id2]`
  Specify user ids.
- `--user-name [name1, name2]`
  Specify user names.

#### EXAMPLES

- To add action for smsmms with name 'smsmms test', user id '1234':

```bash
brivo video action add smsmms --name 'smsmmstest' --user-id 'ca08135f'
```

#### Output

**Successful Output Example:**

```
sms action added successfully (id: fcdd212e-d378-4ecf-8714-dc1788c7a9b6)
```

**Error Output Example:**

```text
failed to add action — users.0.id: ID must be 8 lowercase letters or digits. (status: 400)
```

### webhook

Add webhook action.

#### Usage:

```
brivo video action add webhook [options] [general options]
```

#### Required Options:

- `--name [name] `
  Specify action name.
- `--url [url]`
  Specify url.

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.

#### EXAMPLES

- To add action for webhook with name 'webhook test', url 'https://\*\*\*.com/':

```bash
brivo video action add webhook --url 'https://***.com/' --name 'webhook test'
```

#### Output

**Successful Output Example:**

```
webhook action added successfully (id: 9269483b-9300-4e45-a2ab-0c087e93c09e)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: url (status: 400)
```

### zapier

Add zapier action.

#### Usage:

```
brivo video action add zapier [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify action name.
- `--url [url]`
  Specify url.

#### Options:

- `--disable`
  Set the action status to disabled (enabled by default).
- `--notes [notes]`
  Specify notes.

#### EXAMPLES

- To add action for zapier with name 'name' and url 'https://.../':

```bash
brivo video action add zapier --name 'zapier cli' --url 'https://mail.******.com/'
```

#### Output

**Successful Output Example:**

```text
zapier action added successfully (id: 9f0121aa-1241-46d4-884b-110ca780f3e7)
```

**Error Output Example:**

```text
failed to add action — Invalid argument: url (status: 400)
```

---

### delete

Delete an action from the action list.

#### Usage:

```
brivo video action delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify ID of the action to delete.
- `--name [name]`
  Specify name of the action to delete.

#### EXAMPLES

- To delete an action by id:

```bash
brivo video action delete --id 'ed4e7090-23ee-41dc-bf5a-58df32cdd960'
```

- To delete an action by name:

```bash
brivo video action delete --name 'My Action'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the action: My Action (ed4e7090-23ee-41dc-bf5a-58df32cdd960)
```

**Error Output Example:**

```text
error: unable to delete the action: the resource was not found (status: 404)
```

---

### set

Update action.

#### DESCRIPTION

The `action set` command allows you to update a specific setting for one or more actions.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
You can use selectors (like `--id`, `--name`, `--action-type`) to target specific actions.

#### Usage:

```
brivo video action set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `audio`
  Set the audio clip (supported by: playAudioClip).
- `bounding-box`
  Enable or disable bounding box (use --enable or --disable) (supported by: immix).
- `camera`
  Set the cameras the audio plays on (supported by: playAudioClip).
- `device-id <device-id>`
  Set the device id (supported by: outputPort).
- `duration <duration>`
  Set the duration in seconds (supported by: outputPort).
- `email <email>`
  Set the email address (supported by: immix, ebus).
- `include-device-from-event`
  Enable or disable playing the audio on the device that triggered the alert (use --enable or --disable) (supported by: playAudioClip).
- `include-devices-from-rule`
  Enable or disable playing the audio on the devices targeted by the triggering rule (use --enable or --disable) (supported by: playAudioClip).
- `max-per-hour <max-per-hour>`
  Set the max per hour (supported by: notification).
- `name <name>`
  Set the action name (supported by: all types).
- `notes <notes>`
  Set notes (supported by: all types).
- `notification-type <type>`
  Set notification types (supported values: email, push) (supported by: notification).
- `password <password>`
  Set the password (supported by: immix, ebus).
- `port <port>`
  Set the port id (supported by: immix, outputPort, ebus).
- `rearm <rearm>`
  Set the rearm in seconds (supported by: notification).
- `speaker`
  Set the speakers the audio plays on (supported by: playAudioClip).
- `status`
  Enable or disable the action (use --enable or --disable) (supported by: all types).
- `tls`
  Enable or disable tls (use --enable or --disable) (supported by: immix).
- `url <url>`
  Set the url (supported by: immix, sentinel, webhook, zapier, ebus).
- `user`
  Set the users (supported by: immix, notification, sms, ebus).

#### Common Options:

- `--csv`
  Display details in csv format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in csv format in google sheet.
- `--header`
  Display column headers in the result.

#### `action set status` Options:

- `--enable`
  Enable the action.
- `--disable`
  Disable the action.

#### `action set tls` Options:

- `--enable`
  Enable tls.
- `--disable`
  Disable tls.

#### `action set bounding-box` Options:

- `--enable`
  Enable bounding box.
- `--disable`
  Disable bounding box.

#### `action set include-device-from-event` Options:

- `--enable`
  Enable playing the audio on the device that triggered the alert.
- `--disable`
  Disable playing the audio on the device that triggered the alert.

#### `action set include-devices-from-rule` Options:

- `--enable`
  Enable playing the audio on the devices targeted by the triggering rule.
- `--disable`
  Disable playing the audio on the devices targeted by the triggering rule.

#### `action set audio` Options:

- `--audio-id [audio id]`
  Specify the audio clip by id.
- `--audio-name [audio name]`
  Specify the audio clip by name.

#### `action set camera` Options:

- `--camera-esn [esn1, esn2]`
  Specify the cameras by esn.
- `--camera-name [name1, name2]`
  Specify the cameras by name.

#### `action set speaker` Options:

- `--speaker-id [id1, id2]`
  Specify the speakers by id.
- `--speaker-name [name1, name2]`
  Specify the speakers by name.

#### `action set user` Options:

- `--user-id [id1, id2]`
  Specify the users by id (supported by: notification, sms).
- `--user-name [name1, name2]`
  Specify the users by name (supported by: immix, notification, sms, ebus).

#### Selectors:

- `--id [id1, id2]`
  Filter by action ids (use '\*' to apply to all actions).
- `--name [name1, name2]`
  Filter by action names.
- `--action-type [type]`
  Filter by action types (supported values: immix, sentinel, notification, webhook, zapier, outputPort, smsMmsNotification, ebus, playAudioClip).

#### EXAMPLES

```bash
# Rename an action by id
brivo video action set name 'zapier update' --id '76e44752-cc39-4e9f-b65c-9313b961a896'

# Update notes for an action by name
brivo video action set notes 'zapier action' --name 'My Zapier Action'

# Disable an action by id
brivo video action set status --disable --id '76e44752-cc39-4e9f-b65c-9313b961a896'

# Set url for all immix actions
brivo video action set url 'https://new-url.com' --action-type 'immix'

# Set user ids for a notification action and export to CSV
brivo video action set user --user-id 'ca08f135,ca08f246' --name 'My Notification' --csv --header

# Disable all actions
brivo video action set status --disable --id '*'

# Change the audio clip of a playAudioClip action by audio clip name
brivo video action set audio --audio-name 'door chime' --name 'play clip test'

# Change the audio clip of a playAudioClip action by audio clip id
brivo video action set audio --audio-id 'ab12cd34' --name 'play clip test'

# Replace the cameras a playAudioClip action plays on
brivo video action set camera --camera-esn '1001abcd,1002abcd' --name 'play clip test'

# Replace the speakers a playAudioClip action plays on
brivo video action set speaker --speaker-name 'Front Door Speaker' --name 'play clip test'

# Play the audio on the devices targeted by the triggering rule
brivo video action set include-devices-from-rule --enable --name 'play clip test'
```

#### Output

When running an `action set` command with `--csv` and `--header`, the output will be in CSV format and is suitable for scripting and automation.

**Successful Output Example:**

```csv
Updated action for 1/1 action

"Action Id","Action Name","Is Successful"
"76e44752-cc39-4e9f-b65c-9313b961a896","zapier update","yes"
```

**Error Output Example:**

```csv
Updated action for 0/1 action

"Action Id","Action Name","Is Successful","Error Reason"
"76e44752-cc39-4e9f-b65c-9313b961a896","zapier update","no","the resource was not found (response status: 404)"
```

**Scripting/AI Usage Notes:**

- The first line indicates how many actions were updated successfully.
- The CSV output can be parsed to check the `"Is Successful"` column for `"yes"` or `"no"`.
- If an error occurs, the `"Error Reason"` column will contain the error message.
- This format is ideal for automation: scripts can check for `"yes"`/`"no"` and handle errors accordingly.

#### NOTES:

- Use `--id '*'` to apply a setting to all actions. This cannot be combined with other selectors.
- `action set audio`: `--audio-id` and `--audio-name` options are mutually exclusive.
- `action set camera`, `action set speaker` and `action set user`: both options can be used together. `camera` and `speaker` replace only their own devices; the audio clip and the other device kind are preserved.
- `action set include-device-from-event` and `action set include-devices-from-rule` are mutually exclusive: enabling one turns the other off.
- Cameras given with `--camera-esn` or `--camera-name` must exist and be paired with a speaker; otherwise that action is reported as failed.
- If an action's type does not support the setting (see the `supported by` list for each parameter), that action is reported as failed in the output.

---

# audioclip - Manage Audio Clips

## NAME

`audioclip` - manage and interact with speaker audio clips.

## SYNOPSIS

```
brivo video audioclip [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `audioclip` command allows you to manage audio clips for the account. Audio clips are `.mp3` files that can be played through speakers via actions.

> To download an audio clip file, use [`brivo video download audioclip`](#audioclip).

## COMMANDS

### list

#### Usage:

```
brivo video audioclip list [options] [selectors] [general options]
```

List all audio clips.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  Display details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display size, created date, and editable status.

#### Selectors:

- `--id [id1, id2]`
  Filter by audio clip ids.
- `--name [name]`
  Filter by audio clip name.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

#### Examples:

- To list all audio clips:

```bash
brivo video audioclip list
```

- To list all audio clips in CSV format with headers:

```bash
brivo video audioclip list --csv --header
```

Output:

```
"Id","Name"
"550e8400-e29b-41d4-a716-446655440001","Access Denied"
"550e8400-e29b-41d4-a716-446655440006","Attention Chime"
```

- To list audio clips with extended details:

```bash
brivo video audioclip list --long --csv --header
```

Output:

```
"Id","Name","Size","Created At","Is Editable"
"550e8400-e29b-41d4-a716-446655440001","Access Denied","31.32 KB","2026-03-09T05:10:48.493Z","no"
"550e8400-e29b-41d4-a716-446655440006","Attention Chime","24.79 KB","2026-03-09T05:10:48.493Z","no"
```

- To search for audio clips by name:

```bash
brivo video audioclip list --name "Access"
```

### add

#### Usage:

```
brivo video audioclip add [options] [general options]
```

Upload an audio clip file.

#### Options:

- `-f, --file [file-path]`
  Path to the local audio file to upload. Supported formats: mp3, wav, ogg, m4a. (required)
- `-n, --name [name]`
  Display name for the audio clip. (required)

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--time`
  Display time taken to execute the command.

#### Examples:

- To upload an audio clip:

```bash
brivo video audioclip add --file /path/to/sample.mp3 --name "Sample"
```

- To upload an audio clip with debug output:

```bash
brivo video audioclip add --file /path/to/sample.mp3 --name "Sample" --debug
```

### set

#### Usage:

```
brivo video audioclip set [parameter] [value] [options] [selectors] [general options]
```

Update audio clip details.

#### Parameters:

- `name <new-name>`
  Set the name of the audio clip.

#### Selectors:

- `--id [id]`
  Filter by audio clip id.
- `--name [name]`
  Filter clips by name.

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  Display details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

#### Examples:

- To rename an audio clip by id:

```bash
brivo video audioclip set name "New Name" --id 550e8400-e29b-41d4-a716-446655440001
```

- To rename an audio clip by its current name:

```bash
brivo video audioclip set name "New Name" --name "Access Denied"
```

#### Output

**Successful Output Example:**

```
Updated audio clip for 1/1 audio clip

"Id","Name","Is Successful"
"550e8400-e29b-41d4-a716-446655440001","New Name","yes"
```

**Error Output Example:**

```
Updated audio clip for 0/1 audio clip

"Id","Name","Is Successful","Error Reason"
"550e8400-e29b-41d4-a716-446655440001","Access Denied","no","an audio clip with this name already exists (response status: 400)"
```

### delete

Delete an audio clip.

#### Usage:

```
brivo video audioclip delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the audio clip to delete.
- `--name [name]`
  Specify name of the audio clip to delete.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--time`
  Display time taken to execute the command.

#### Examples:

- To delete an audio clip by id:

```
brivo video audioclip delete --id 550e8400-e29b-41d4-a716-446655440001
```

- To delete an audio clip by name:

```
brivo video audioclip delete --name "Access Denied"
```

#### Output

**Successful Output Example:**

```text
successfully deleted the audio clip: Test (550e8400-e29b-41d4-a716-446655440001)
```

**Error Output Example:**

```text
error: unable to delete the audio clip: the resource was not found (status: 404)
```

---

# role - Manage Roles

## NAME

`role` - manage and interact with roles.

## SYNOPSIS

```
brivo video role [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `role` command allows you to manage roles in current user's account, including listing, adding, updating and deleting roles.

## COMMANDS

### list

List of all roles in current user's account.

#### Usage

```
brivo video role list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: role-id, role-name, users, auto-assigned).
- `-l, --long`
  Display details of role including role id, is assignable and permissions.

#### Selectors:

- `--role [role name]`
  Filter by role name.
- `--role-id [id1, id2]`
  Filter by role IDs.

## EXAMPLES

- To list all roles with headers in CSV format:

```bash
brivo video role list --header --csv
```

#### Output

```csv
"role name","description","users","auto assigned"
"Administrator","Default administrator role","3","false"
"Test role 724","Test role 724","1","false"
```

- To get role with role name 'Viewers' in CSV format with headers:

```bash
brivo video role list --role 'Viewers' --header --csv
```

#### Output

```csv
"role name","description","users","auto assigned"
"Administrator","Default administrator role","3","false"
```

- To get roles with id '1234,4321' in long list and CSV format with headers:

```bash
brivo video role list --role-id '8b284309-062a-4d50-af1c-fff4de07f122, 7e7b9e69-5112-4bb2-ba4e-08c061f8dbd5' --header --csv --long
```

#### Output

```csv
"role name","description","users","auto assigned","role id","is assignable","permissions"
"Viewers","Default viewer role","3","false","8b284309-062a-4d50-af1c-fff4de07f122","true","viewLiveVideo,viewHistoricVideo,downloadVideo,viewPreviewVideo"
"Administrator","Default administrator role","3","false","8b284309-062a-4d50-af1c-fff4de07f122","true","viewLiveVideo,viewHistoricVideo,downloadVideo,viewPreviewVideo"
```

### set

Edit role settings.

#### DESCRIPTION

The `role set` command allows you to update a specific setting for one or more roles.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (`--role-id` or `--role`) to target specific roles.

#### Usage:

```
brivo video role set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `auto-assign`
  Enable or disable automatic assignment for roles.
- `description <description>`
  Set the role description.
- `name <role-name>`
  Set the role name.
- `permission <permissions>`
  Enable or disable the given comma-separated permissions. (values:
  `viewVSP`, `editMap`, `talkDown`, `editUsers`, `controlPTZ`, `editSharing`, `exportUsers`, `viewArchive`, `editArchive`, `viewVSPRule`, `editVSPRule`, `editAccounts`, `viewAuditLog`,
  `editSpeakers`, `viewLiveVideo`, `administrator`, `createLayouts`, `downloadVideo`, `upgradeEdition`, `addEditSpeakers`, `viewVehicleList`, `editVehicleList`, `viewAutomations`,
  `editAutomations`, `editPTZStations`, `editMotionAreas`, `viewPreviewVideo`, `turnCamerasOnOff`, `viewHistoricVideo`, `layoutAdministrator`, `editAllCameraSettings`,
  `addEditBridgesCameras`, `editNoBillingDeviceSettings`, `viewInvoice`, `addRemovePayment`, `placeOrders`, `viewShipments`, `editResellerUsers`, `editAdminUsers`, `viewPricingInformation`, `viewResellerProgramInformation`).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### `role set auto-assign` Options:

- `--enable`
  Enable automatic assignment for roles.
- `--disable`
  Disable automatic assignment for roles.

#### `role set permission` Options:

- `--enable`
  Enable the given permissions.
- `--disable`
  Disable the given permissions.

#### Selectors:

- `--role [role name]`
  Filter by role name.
- `--role-id [id1, id2]`
  Filter by role IDs.

#### EXAMPLES

```bash
# Rename a role
brivo video role set name 'Site Viewers' --role 'Viewers'

# Update a role's description
brivo video role set description 'Default viewer role for new users' --role-id '8b284309-062a-4d50-af1c-fff4de07f122'

# Enable automatic assignment for a role
brivo video role set auto-assign --enable --role 'Viewers'

# Disable automatic assignment for a role
brivo video role set auto-assign --disable --role 'Viewers'

# Enable permissions for a role
brivo video role set permission 'viewLiveVideo,downloadVideo' --enable --role 'Viewers'

# Disable permissions for a role
brivo video role set permission 'editMap,editUsers' --disable --role-id '8b284309-062a-4d50-af1c-fff4de07f122'

# Update a role and export the result to CSV
brivo video role set permission 'viewLiveVideo' --enable --role 'Viewers' --csv --header
```

#### Output

When running a `role set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated role for 1/1 role

"Role Id","Role Name","Is Successful"
"8b284309-062a-4d50-af1c-fff4de07f122","Viewers","yes"
```

**Error Output Example:**

```csv
Updated role for 0/1 role

"Role Id","Role Name","Is Successful","Error Reason"
"8b284309-062a-4d50-af1c-fff4de07f122","Viewers","no","invalid request (response status: 400)"
```

### delete

Delete a role.

#### Usage:

```
brivo video role delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify ID of the role to delete.
- `--name [name]`
  Specify name of the role to delete.

#### EXAMPLES

- To delete a role by id:

```bash
brivo video role delete --id '8b284309-062a-4d50-af1c-fff4de07f122'
```

- To delete a role by name:

```bash
brivo video role delete --name 'Viewers'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the role: Viewers (8b284309-062a-4d50-af1c-fff4de07f122)
```

**Error Output Example:**

```text
error: unable to delete the role: not found (status: 404)
```

### add

Add a role.

#### Usage:

```
brivo video role add [options] [general options]
```

#### Required Options:

- `-n, --name [name]`
  Specify name of the role.
- `--permissions [permissions]`
  Specify permissions for the role as comma separated values (supported permissions: viewVSP, editMap, talkDown, editUsers, controlPTZ, editSharing, exportUsers, viewArchive, editArchive, viewVSPRule, editVSPRule, editAccounts, viewAuditLog, editSpeakers, viewLiveVideo, administrator, createLayouts, downloadVideo, upgradeEdition, addEditSpeakers, viewVehicleList, editVehicleList, viewAutomations, editAutomations, editPTZStations, editMotionAreas, viewPreviewVideo, turnCamerasOnOff, viewHistoricVideo, layoutAdministrator, editAllCameraSettings, addEditBridgesCameras, editNoBillingDeviceSettings, viewInvoice, addRemovePayment, placeOrders, viewShipments, editResellerUsers, editAdminUsers, viewPricingInformation, viewResellerProgramInformation).

#### Options:

- `--auto-assign`
  Automatically assign this role to new users.
- `--description [description]`
  Specify description for the role.

#### EXAMPLES

- To add a role named 'Viewers' with live and historic video permissions:

```bash
brivo video role add --name 'Viewers' --permissions 'viewLiveVideo,viewHistoricVideo' --auto-assign
```

- To add a role with description:

```bash
brivo video role add --name 'Auditors' --permissions 'viewAuditLog' --description 'Read-only audit access' --auto-assign
```

#### Output

**Successful Output Example:**

```text
successfully added the role: (id: 8b284309-062a-4d50-af1c-fff4de07f122)
```

**Error Output Example:**

```text
error: unable to add role: conflict (status: 409)
```

---

# site - Manage Sites

## NAME

`site` - manage and interact with sites.

## SYNOPSIS

```
brivo video site [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `site` command allows you to manage sites, including adding, listing, and deleting sites.

## COMMANDS

### add

Add a new site.

#### Usage:

```
brivo video site add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify site name.

#### Options:

- `--address [address]`
  Specify street address.
- `--city [city]`
  Specify city.
- `--country [country]`
  Specify country.
- `--default-site`
  Set as the default site for automatic device assignment (default: false).
- `--postal-code [postal-code]`
  Specify postal code.
- `--region [region]`
  Specify region.

#### EXAMPLES

- To add a new site:

```bash
brivo video site add --name 'Eagle Eye Bangalore' --address 'Sri Krishna Temple Road, Indira Nagar' --city 'Bangalore' --region 'Karnataka' --postal-code '560038' --country 'India'
```

#### Output

**Successful Output Example:**

```text
successfully added the site: Demo site (id: 83860e96-cd90-4b32-ba41-5866e3088927)
```

**Error Output Example:**

```text
error: unable to add site: the resource already exists (status: 409)
```

---

### list

List all sites.

#### Usage

```
brivo video site list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: site-id, site-name).
- `-l, --long`
  Display details of site including address, city, region, postal code, country, camera count, bridge count, user count, speaker count, multi camera count.

#### Selectors:

- `--address [address1, address2]`
  Filter by address.
- `--city [city1, city2]`
  Filter by city.
- `--country [country1, country2]`
  Filter by country.
- `--postal-code [code1, code2]`
  Filter by postal code.
- `--region [region1, region2]`
  Filter by region.
- `--site [name1, name2]`
  Filter by sites.
- `--id [id1, id2]`
  Filter by site ids.

## EXAMPLES

- To list all sites in CSV format:

```bash
brivo video site list --csv --header
```

#### Output

```csv
"site name","site id"
"Eagle Eye Bangalore","83860e96-cd90-4b32-ba41-5866e3088927"
"Eagle Eye India 1","5acd0dd1-05a0-4d75-a14b-30e0f4083c70"
```

- To get sites list with site name 'eagle eye', city 'bangalore' in CSV and long list format with header:

```bash
brivo video site list --site 'Eagle Eye Bangalore' --city 'Bangalore' --header -l --csv
```

#### Output

```csv
"site name","site id","address","city","region","postal code","country","camera count","bridge count","user count","speaker count","multi camera count"
"Eagle Eye Bangalore","83860e96-cd90-4b32-ba41-5866e3088927","Sri Krishna Temple Road, Indira Nagar,","Bangalore","Karanataka","560038","India","3","1","-","-","-"
```

- To get sites list with site id '1234', region 'Karnataka' in CSV and long list format with header:

```bash
brivo video site list --id '5acd0dd1-05a0-4d75-a14b-30e0f4083c70' --region 'Karnataka' -l --header --csv
```

#### Output

```csv
"site name","site id","address","city","region","postal code","country","camera count","bridge count","user count","speaker count","multi camera count"
"Eagle Eye India 1","5acd0dd1-05a0-4d75-a14b-30e0f4083c70","Ginserv, Leela Palace Road,, Kodihalli, ","Bangalore","Karnataka","560008","India","21","3","1","-","-"
```

### set

Update site settings.

#### DESCRIPTION

The `site set` command allows you to update a specific field for one or more sites.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (like `--id`, `--site`, etc.) to target specific sites.

#### Usage:

```
brivo video site set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <site-name>`
  Set the site name.
- `address <address>`
  Set the street address.
- `city <city>`
  Set the city.
- `region <region>`
  Set the region.
- `postal-code <postal-code>`
  Set the postal code.
- `country <country>`
  Set the country.
- `default-site`
  Enable or disable as the default site for new devices.

#### `site set default-site` Options:

- `--enable`
  Enable as the default site for new devices.
- `--disable`
  Disable as the default site for new devices.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--address [address1, address2]`
  Filter by address.
- `--city [city1, city2]`
  Filter by city.
- `--country [country1, country2]`
  Filter by country.
- `--postal-code [code1, code2]`
  Filter by postal code.
- `--region [region1, region2]`
  Filter by region.
- `--site [name1, name2]`
  Filter by sites.
- `--id [id1, id2]`
  Filter by site ids (use `'*'` to apply to all sites).

#### EXAMPLES

```bash
# Rename a specific site
brivo video site set name 'Eagle Eye Bangalore' --id '83860e96-cd90-4b32-ba41-5866e3088927'

# Set the street address for a site
brivo video site set address '123 Main St' --site 'Eagle Eye Bangalore'

# Rename the city for all sites currently in a given city
brivo video site set city 'New City' --city 'Old City'

# Set the region for a specific site
brivo video site set region 'Karnataka' --id '83860e96-cd90-4b32-ba41-5866e3088927'

# Set the postal code for a specific site
brivo video site set postal-code '560038' --id '83860e96-cd90-4b32-ba41-5866e3088927'

# Set the country for all sites
brivo video site set country 'India' --id '*'

# Enable default-site  for a specific site
brivo video site set default-site --enable --id '83860e96-cd90-4b32-ba41-5866e3088927'

# Disable default-site  and export the result to CSV
brivo video site set default-site --disable --site 'Eagle Eye Bangalore' --csv --header
```

#### Output

**Successful Output Example:**

```csv
"site id","site name","is successful"
"83860e96-cd90-4b32-ba41-5866e3088927","Eagle Eye Bangalore","yes"
```

**Error Output Example:**

```csv
"site id","site name","is successful","error reason"
"83860e96-cd90-4b32-ba41-5866e3088927","Eagle Eye Bangalore","no","not found (response status: 404)"
```

### delete

Delete a site.

#### Usage:

```
brivo video site delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the site to delete.
- `--name [name]`
  Specify name of the site to delete.

#### EXAMPLES

- To delete a site by id:

```bash
brivo video site delete --id '83860e96-cd90-4b32-ba41-5866e3088927'
```

- To delete a site by name:

```bash
brivo video site delete --name 'Eagle Eye Bangalore'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the site: Eagle Eye Bangalore (83860e96-cd90-4b32-ba41-5866e3088927)
```

**Error Output Example:**

```text
error: unable to delete the site: not found (status: 404)
```

---

# download - Manage Downloads

## NAME

`download` - manage and interact with downloads, including videos and previews.

## SYNOPSIS

```
brivo video download [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `download` command allows you to export, list, get and delete video downloads, get previews, and download audio clips.

#### Usage:

```
brivo video download [command] [options]
```

## COMMANDS

### video

Manage video downloads.

#### Usage:

```
brivo video download video [command] [options]
```

#### Subcommands:

##### list

List all videos.

#### Usage:

```
brivo video download video list [options] [selectors] [general options]
```

###### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. Supported values: id, name, dfilename.
- `-l, --long`
  Display details of videos, including id, name, dfilename, camera id, start time, end time, timezone.

###### Selectors:

- `-C, --camera [camera]`
  Filter by camera name.
- `--esn [esn]`
  Filter by camera esn.

---

##### video export

Export video.

#### Usage:

```
brivo video download video export [options] [general options]
```

#### Required Options:

- `-s, --start-time [start time]`
  Specify start time.

###### Options:

- `-C, --camera [camera]`
  Specify camera name.
- `-e, --end-time [end time]`
  Specify end time.
- `--esn [esn]`
  Specify camera ESN.
- `--length [length]`
  Specify length from start time in seconds.
- `--max-length [max length] `
  Specify maximum duration in seconds for time-lapse video.
- `--name [name]`
  Specify export file name.
- `-T, --timezone [timezone]`
  Specify timezone for timestamp (default: camera's timezone).
- `--time-lapse`
  Export a time-lapsed video.
- `--timestamp`
  Specify timestamp.

---

##### video get

Download video.

#### Usage:

```
brivo video download video get [options] [general options]
```

###### Options:

- `--dfilename [dfilename]`
  Specify file name to download.
- `--directory [directory]`
  Specify output directory.
- `-f, --file-name [file-name]`
  Specify override output file name.
- `--id [id]`
  Specify id of video to be downloaded.
- `--name [name]`
  Specify name of video to be downloaded.

---

##### video delete

Delete a video by ID.

#### Usage:

```
brivo video download video delete <video-id> [general options]
```

###### Arguments:

- `<video-id>`
  The ID of the video to delete.

---

### preview

Download preview.

#### Usage:

```
brivo video download preview [options] [selectors] [general options]
```

#### Required Options:

- `-s, --start-time [start time]`
  Specify start time.

#### Options:

- `--directory [directory]`
  Specify output directory.
- `-e, --end-time [end time]`
  Specify end time.
- `--length [length]`
  Specify length from start time in seconds.
- `--overlay`
  Specify overlay.
- `-T, --timezone [timezone]`
  Specify timezone for timestamp (default: camera's timezone).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

---

### audioclip

Download an audio clip.

#### Usage:

```
brivo video download audioclip [options] [general options]
```

#### Options:

- `--directory [directory]`
  Specify output directory.
- `-f, --file-name [file-name]`
  Specify override output file name. If the provided extension does not match the format returned by the server, it is replaced automatically.
- `--id [id]`
  Specify id of the audio clip to download. (required if `--name` is not provided)
- `--name [name]`
  Specify name of the audio clip to download. (required if `--id` is not provided)

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

#### Output

**Successful Output Example:**

```text
downloading audio clip |========================================| 100% | 31.32 KB/31.32 KB
audio clip downloaded successfully: sample.mp3
```

**Error Output Example:**

```text
error: unable to download audio clip: the resource was not found (status: 404)
```

---

### archive

Download an archive.

#### Usage:

```
brivo video download archive [options] [general options]
```

#### Options:

- `--output-directory [output-directory]`
  Specify the local directory to save the download (default: current directory).
- `--id [archive-id]`
  Specify the id of the archive to be downloaded. (required if `--name` is not provided)
- `--name [archive-name]`
  Specify the name of the archive to be downloaded. (required if `--id` is not provided)
- `--archive-directory [archive-directory]`
  Filter by parent directory in the archive when searching by name.
- `-f, --file-name [file-name]`
  Specify override output file name.

#### General Options:

- `--call-time`
  Display API response time.
- `-d, --debug`
  Display detailed debug output.
- `-h, --help`
  Display help.
- `--prompt`
  Display user confirmation prompts.
- `--time`
  Display time taken to execute the command.

#### Output

**Successful Output Example:**

```text
downloading archive |========================================| 100% | 31.32 MB/31.32 MB
archive downloaded successfully: sample.mp3
```

**Error Output Example:**

```text
error: unable to download archive file: File write error: EACCES: permission denied, open '/Sample.zip'
```

---

## EXAMPLES

- To list all videos available for download:

```bash
brivo video download video list
```

- To list videos with specific details in CSV format:

```bash
brivo video download video list --include 'id,name,dfilename' --csv --header
```

- To export a video with timestamp:

```bash
brivo video download video export --esn 12345 --start-time "20241001000000.000" --end-time "20241001010000.000" --timestamp
```

- To download a specific video by ID:

```bash
brivo video download video get --id "12345" --directory "/path/to/save"
```

- To download a preview from a camera:

```bash
brivo video download preview --esn 12345 --start-time "20241001000000.000" --end-time "20241001010004.000" --directory "/path/to/save"
```

- To download preview from cameras with specified bridge esn and camera status online:

```bash
brivo video download preview --bridge-esn 12345 --status 'online' --start-time "20241001000000.000" --length 3
```

- To delete a video by ID:

```bash
brivo video download video delete video123
```

- To download an audio clip by ID:

```bash
brivo video download audioclip --id 550e8400-e29b-41d4-a716-446655440001
```

- To download an audio clip by name:

```bash
brivo video download audioclip --name "Access Denied"
```

- To download an audio clip to a specific directory:

```bash
brivo video download audioclip --id 550e8400-e29b-41d4-a716-446655440001 --directory /path/to/save
```

- To download an audio clip with a custom file name:

```bash
brivo video download audioclip --id 550e8400-e29b-41d4-a716-446655440001 -f "my-clip.mp3"
```

- To download an archive by id:

```bash
brivo video download archive --id 550e8400-e29b-41d4-a716-446655440001 --output-directory "/path/to/save"
```

- To download an archive by name:

```bash
brivo video download archive --name "Sample File" --output-directory "/path/to/save"
```

- To download a file inside a specific folder:

```bash
brivo video download archive --name "video.mp4" --archive-directory "/bundle SFC 2026-05-20" --output-directory "/path/to/save"
```

- To download an archive with a custom file name:

```bash
brivo video download archive --id 550e8400-e29b-41d4-a716-446655440001 --output-directory "/path/to/save" -f "my-clip.mp3"
```

---

# job - Manage Jobs

## NAME

`job` - manage and interact with jobs.

## SYNOPSIS

```
brivo video job [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `job` command allows you to list and manage jobs in the system.

## COMMANDS

### list

List jobs.

#### Usage:

```
brivo video job list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--jobid [id]`
  Filter by job ID.
- `--jobstate [state]`
  Filter by job state (supported values: pending, started, failure, success, revoked).

## EXAMPLES

- To list all jobs:

```bash
brivo video job list --csv
```

#### Output

```csv
"dfe14ab2-b33d-4a6e-ab73-c4a446c8f1ac","reports.vsp-events","failure","0%"
"20146d9d-1752-447c-b35f-1b76d5f25a4f","reports.vsp-events","failure","0%"
```

- To list jobs with headers in CSV format:

```bash
brivo video job list --csv --header
```

#### Output

```csv
"id","type","state","progress"
"dfe14ab2-b33d-4a6e-ab73-c4a446c8f1ac","reports.vsp-events","failure","0%"
"20146d9d-1752-447c-b35f-1b76d5f25a4f","reports.vsp-events","failure","0%"
```

- To list jobs with a specific state:

```bash
brivo video job list --jobstate success --header --csv
```

#### Output

```csv
"id","type","state","progress"
"8126210f-ed1e-471e-b8b6-6ccf2c58a3fe","reports.audit-log","success","100%"
"2493b136-96a1-45b0-b553-789503981702","reports.audit-log","success","100%"
```

- To list pending jobs and save to file:

```bash
brivo video job list --jobstate pending --csv --file-name pending_jobs.csv
```

- To list a specific job by ID:

```bash
brivo video job list --jobid "123456"
```

### delete

Delete a job by ID.

#### Usage:

```
brivo video job delete <id> [general options]
```

#### Arguments:

- `<id>`
  ID of the job to delete.

## EXAMPLES

- To delete a job by ID:

```bash
brivo video job delete "dfe14ab2-b33d-4a6e-ab73-c4a446c8f1ac"
```

#### Output

```
successfully deleted the job: dfe14ab2-b33d-4a6e-ab73-c4a446c8f1ac
```

---

# video - Manage Recorded Videos

## NAME

`video` - manage and interact with recorded videos.

## SYNOPSIS

```
brivo video [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `video` command allows you to check the status of preview recordings.

#### Usage:

```
brivo video [command] [options]
```

## COMMANDS

### previewrecordingstatus

Get the status of preview recording.

#### Usage:

```
brivo camera previewrecordingstatus [options] [general options]
```

#### Required Options:

- `--esn [esn1, esn2]`
  Specify esns of the camera (use '\*' to apply to all cameras).
- `-s, --start-time [start time]`
  Specify video start time.

#### Optional Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify video end time.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Actions:

- If ESNs and start time are provided, it checks the preview recording status. If the `--google-sheet` option is provided, the statuses will be listed in Google Sheets.

## EXAMPLES

- To check the status of a preview recording:

```bash
brivo camera previewrecordingstatus --esn 1005f355 --start-time  2024-11-17T09:20:54.619+00:00 --end-time  2024-11-18T09:20:54.619+00:00 --debug
```

---

# vsp - Manage Vehicle Surveillance Package (VSP) Events, Alerts, and Visits

## NAME

`vsp` - manage and retrieve Vehicle Surveillance Processing events, alerts, and visits.

## SYNOPSIS

```
brivo video vsp [command] [options]
```

## DESCRIPTION

The `vsp` command allows you to manage and retrieve VSP events, alerts and visits details based on parameters such as time, vehicle characteristics, and alert types.

## COMMANDS

### event list

List VSP events.

#### Usage:

```
brivo video vsp event list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify LPR end time; ensure that the --start-time option is used.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate chart in HTML file.
- `-s, --start-time [start time]`
  Specify LPR start time.

#### Selectors:

- `-a, --access-type [access type1, access type2]`
  Filter by access types.
- `-b, --body-type [body type1, body type2]`
  Filter by vehicle body types.
- `-c, --color [color1, color2]`
  Filter by vehicle colors.
- `-D, --direction [direction1, direction2]`
  Filter by direction of the vehicle.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--lp [lp]`
  Filter by license plate number.
- `-m, --make [make1, make2]`
  Filter by vehicle makes.
- `--site [site name1, site name2]`
  Filter by site name. Provide a comma-separated list of site names.
- `--site-id [site id1, site id2]`
  Filter by site id. Provide a comma-separated list of site IDs.

#### Notes:

- If you haven't specified any start-time and end-time it will take last 24 hours as default timestamps.

#### Actions:

- If `--html` is specified, it generates a report of VSP events.
- If not, it retrieves VSP events and saves them according to the specified options.

#### EXAMPLES

- To get VSP events for a specific time frame:

```bash
brivo video vsp event list --start-time "20241001000000.000" --end-time "20241001235959.000"
```

---

### alert list

List VSP alerts.

#### Usage:

```
brivo video vsp alert list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify LPR end time; ensure that the --start-time option is used.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate chart in HTML file.
- `-s, --start-time [start time]`
  Specify LPR start time.

#### Selectors:

- `-a, --allowed-vehicle`
  Filter by alert type - allowed vehicle.
- `-c, --count-of-license-plate`
  Filter by alert type - count of license plate.
- `-D, --denied-vehicle`
  Filter by alert type - denied vehicle.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `-H, --hotlist`
  Filter by alert type - hotlist.
- `--site [site name1, site name2]`
  Filter by alerts in the specified sites. Provide a comma-separated list of site names.
- `--site-id [site id1, site id2]`
  Filter by alerts in the specified sites. Provide a comma-separated list of site IDs.
- `-u, --unregistered-vehicle`
  Filter by alert type - unregistered vehicle.
- `-w, --watch-vehicle`
  Filter by alert type - watch vehicle.

#### Notes:

- If you haven't specified any start-time and end-time it will take last 24 hours as default timestamps.

#### Actions:

- If `--html` is specified, it generates a report of VSP alerts.
- If not, it retrieves VSP alerts and saves them according to the specified options.

#### EXAMPLES

- To get VSP alerts for allowed vehicles:

```bash
brivo video vsp alert list --start-time 2024-11-17T09:20:54.619+00:00 --end-time 2024-11-18T09:20:54.619+00:00 --allowed-vehicle
```

---

### visit list

List VSP visits. A visit represents a vehicle's entry and exit at a monitored location.

#### Usage:

```
brivo video vsp visit list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items (supported values: plate, state, duration, site-name, entry-timestamp, exit-timestamp, entry-camera, exit-camera).
- `-l, --long`
  Display extended visit details including id, site id, entry camera id, entry event id, exit camera id, exit event id.

#### Selectors:

- `--event-id [id]`
  Filter by event id.
- `--max-count [max-count]`
  Filter by maximum number of visits to display (default: 25).
- `--plate [plate]`
  Filter by exact license plate number.
- `--plate-fuzzy [plate]`
  Filter by license plate number with fuzzy matching.
- `--site [name1, name2]`
  Filter by site names.
- `--site-id [id1, id2]`
  Filter by site ids.

#### EXAMPLES

- To list the 10 most recent visits:

```bash
brivo video vsp visit list --max-count 10
```

- To list visits for a specific license plate:

```bash
brivo video vsp visit list --plate ABC123
```

- To list visits at a specific site with extended details:

```bash
brivo video vsp visit list --site "Main Office" --long
```

- To list visits showing only plate and site name:

```bash
brivo video vsp visit list --include plate,site-name
```

- To save visits to a CSV file:

```bash
brivo video vsp visit list --max-count 100 --csv --file-name visits.csv
```

---

# vehiclelist - Manage Vehiclelist

## NAME

`vehiclelist` - manage and interact with vehiclelist.

## SYNOPSIS

```
brivo video vehiclelist [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `vehiclelist` command allows you to manage vehiclelist and list all vehiclelist.

## COMMANDS

### add

Add vehiclelist.

#### Usage:

```
brivo video vehiclelist add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify vehiclelist name.

#### Options:

- `--camera [camera1, camera2]`
  Specify camera names.
- `--disable`
  Set the vehiclelist status to disabled (enabled by default).
- `--esn [esn1, esn2]`
  Specify camera esns.
- `--notes [notes]`
  Specify notes.

#### EXAMPLES

- To add a vehiclelist with name 'name' and cameras '108 Test camera (RMA ROOM), 117 Test camera (Server ROOM)' :

```bash
brivo video vehiclelist add --name 'vehiclelist test' --camera '108 Test camera (RMA ROOM), 117 Test camera (Server ROOM)'
```

#### Output

**Successful Output Example:**

```text
successfully added vehiclelist: (id: dd5b1209-408d-4c13-aaa5-85da4a4719ba)
```

**Error Output Example:**

```text
unable to add vehiclelist: name already exists (status: 409)
```

### delete

Delete a vehiclelist.

#### Usage:

```
brivo video vehiclelist delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the vehiclelist to delete.
- `--name [name]`
  Specify name of the vehiclelist to delete.

#### EXAMPLES

- To delete a vehiclelist with name 'test':

```bash
brivo video vehiclelist delete --name 'test'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the vehiclelist: My Hotlist (92cb225e-0c6a-4599-80e4-76b01ecd9c09)
```

**Error Output Example:**

```text
error: unable to delete the vehiclelist: resource not found (status: 404)
```

#### Notes:

- Either --name or --id option must be provided.

### list

List all vehiclelist

#### Usage:

```
brivo video vehiclelist list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display associated items. Supported values: id, name.
- `-l, --long`
  Display details of vehicles, including camera names, site names, notes.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--id [id1, id2]`
  Filter by vehiclelist ids.
- `--name [name]`
  Filter by vehiclelist name.
- `--plate [plate1, plate2]`
  Filter by license plate numbers.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

## EXAMPLES

- To get vehiclelist list in CSV format with header:

```bash
brivo video vehiclelist list --csv --header
```

#### Output

```csv
"id","name","status","vehicle count","camera count","site count"
"406cdb01-3383-44d9-8884-7de9eefd6106","Testtt558","active","","12",""
"2ae96131-707a-46b3-ac87-5bcb427e9141","Test1234","active","1","12",""
"9ac3a7a6-040c-4e17-8f1f-632da3c1b0fc","Test0933","active","","12",""
```

- To get vehiclelist list for esn '1234' with vehiclelist name 'my name' in CSV format with headers as long list:

```bash
brivo video vehiclelist list --csv --header -l --esn '1006b36f' --name 'EEN India North'
```

#### Output

```csv
"id","name","status","vehicle count","camera count","site count","camera name","site name","notes"
"416d8e21-a6f0-4b02-93a7-07cd01a9effa","EEN India North","active","19","1","2","108 Test camera (RMA ROOM)","Eagle Eye Bangalore,Eagle Eye India 1","EEN India office North road side facing camera"
```

### set

Update vehiclelist settings.

#### DESCRIPTION

The `vehiclelist set` command allows you to update one or more vehiclelists matching the given selectors.
You can specify the setting to change as `[parameter]`, and the new value as `[value]`.
Use selectors (like `--id`, `--name`, `--site`, etc.) to target one or more vehiclelists. Use `--id '*'` to target all vehiclelists.

#### Usage:

```
brivo video vehiclelist set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <vehiclelist-name>`
  Update the vehiclelist name.
- `notes <notes>`
  Update the vehiclelist notes.
- `camera`
  Update the cameras associated with the vehiclelist (use `--new-esn [esn1, esn2]` or `--new-camera [camera1, camera2]`).
- `status`
  Enable or disable the vehiclelist (use `--enable` or `--disable`).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### `vehiclelist set camera` Options:

- `--new-esn [esn1, esn2]`
  Specify the new camera esns.
- `--new-camera [camera1, camera2]`
  Specify the new camera names.

#### `vehiclelist set status` Options:

- `--enable`
  Enable the vehiclelist.
- `--disable`
  Disable the vehiclelist.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge ESNs.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera ESNs.
- `--id [id1, id2]`
  Filter by vehiclelist ids (use `'*'` to apply to all vehiclelists).
- `--name [name]`
  Filter by vehiclelist name.
- `--plate [plate1, plate2]`
  Filter by license plate numbers.
- `--site [site name1, site name2]`
  Filter by site names.
- `--site-id [site id1, site id2]`
  Filter by site IDs.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### EXAMPLES

```bash
# Rename a vehiclelist
brivo video vehiclelist set name 'Name Check Vehiclelist' --name 'Name check list'

# Update notes
brivo video vehiclelist set notes 'updated notes' --id 'ca020825'

# Set the cameras for a specific vehiclelist by camera name
brivo video vehiclelist set camera --new-camera '108 Test camera (RMA ROOM)' --name 'Name Check Vehiclelist'

# Set the cameras for a specific vehiclelist by camera ESN
brivo video vehiclelist set camera --new-esn '1006b36f' --id 'ca020825'

# Disable vehiclelists by ID
brivo video vehiclelist set status --disable --id 'ca020825, ca04fb15' --header
```

#### Output

When running a `vehiclelist set` subcommand with `--csv` and `--header`, the output is in CSV format suitable for scripting and automation.

**Successful Output Example:**

```csv
Updated vehiclelist for 2/2 vehiclelists

"id","name","is successful"
"ca020825","Name Check Vehiclelist","yes"
"ca04fb15","Second Hotlist","yes"
```

**Error Output Example:**

```csv
Updated vehiclelist for 1/2 vehiclelists

"id","name","is successful","error reason"
"ca020825","Name Check Vehiclelist","yes",""
"ca04fb15","Second Hotlist","no","100f5b5fga is not a valid camera (response status: 400)"
```

## Notes:

- At least one selector option must be provided, or use `--id '*'` to target all vehiclelists.
- `--id '*'` cannot be combined with any other selector.
- `vehiclelist set camera`: `--new-camera` and `--new-esn` can be combined; at least one must be provided.
- `vehiclelist set status`: exactly one of `--enable` or `--disable` must be provided.

---

# vehicle - Manage Vehicle

## NAME

`vehicle` - manage and interact with vehicles.

## SYNOPSIS

```
brivo video vehicle [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `vehicle` command allows you to manage vehicle and list all vehicles.

## COMMANDS

### add

Add vehicle to vehiclelist.

#### Usage:

```
brivo video vehicle add [options] [general options]
```

#### Required Options:

- `--access-type [access-type]`
  Specify access type (supported values: allow, deny).
- `--plate [plate]`
  Specify license plate number.

#### Options:

- `--color [color]`
  Specify color.
- `--make [make]`
  Specify make.
- `--model [model]`
  Specify model.
- `--schedule [schedule]`
  Specify schedule (supported values: workHours, nonWorkHours, fullHours).
- `--tag [tag1, tag2]`
  Specify tags.
- `--valid-from [valid-from]`
  Specify date from which this record is valid (supported format: YYYYMMDDhhmmss.sss).
- `--valid-to [valid-to]`
  Specify date up to which this record is valid (supported format: YYYYMMDDhhmmss.sss).
- `--vehiclelist-id [id]`
  Specify vehiclelist id to add vehicle to.
- `--vehiclelist-name [name]`
  Specify vehiclelist name to add vehicle to.

#### EXAMPLES

- To add a vehicle to vehiclelist with id 1234 access type 'allow' plate number 'ABCDK7' make 'acura' color 'white':

```bash
brivo video vehicle add --access-type allow --plate 'ABCDK7' --vehiclelist-id 'd9e9742c-9522-49e8-bb86-ed7eeb4aa14e' --make acura --color white
```

#### Output

**Successful Output Example:**

```text
successfully added vehicle to the vehiclelist: (id: 06c0c857-07ed-4885-9fe9-9cbf4bee1560)
```

**Error Output Example:**

```text
unable to add vehicle to the vehiclelist: plate already exists (status: 409)
```

### delete

Delete a vehicle from vehiclelist.

#### Usage:

```
brivo video vehicle delete [options] [general options]
```

#### Options:

- `--plate [plate]`
  Specify license plate number of the vehicle to delete.
- `--vehicle-id [id]`
  Specify id of the vehicle to delete.
- `--vehiclelist-id [id]`
  Specify id of the vehiclelist to delete the vehicle from.
- `--vehiclelist-name [name]`
  Specify name of the vehiclelist to delete the vehicle from.

#### EXAMPLES

- To delete a vehicle with plate number 'YUIOPT' from vehiclelist with name 'een north':

```bash
brivo video vehicle delete --plate 'YUIOPT' --vehiclelist-name 'een north'
```

#### Output

**Successful Output Example:**

```text
successfully deleted the vehicle: YUIOPT (8b741095-89fd-420c-93e7-ca2914107761) from the vehiclelist een north (d9e9742c-9522-49e8-bb86-ed7eeb4aa14e)
```

**Error Output Example:**

```text
error: unable to delete the vehicle from vehiclelist: resource not found (status: 404)
```

## Notes:

- Either --vehiclelist-name or --vehiclelist-id option must be provided.
- Either --plate or --vehicle-id option must be provided.

### list

List details of vehicle

#### Usage:

```
brivo video vehicle list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `--id [id]`
  Display details of vehicles with the specified vehiclelist id.
- `--include [value1, value2]`
  Display associated items. Supported values: id, plate.
- `-l, --long`
  Display details of vehicles, including vehicle id, color, make, model, user tags, vehiclelist id.
- `--name [name]`
  Display details of vehicles with the specified vehiclelist name.

#### Selectors:

- `--access-type [type1, type2]`
  Filter by access type (supported values: allow, deny).
- `--plate [plate]`
  Filter by license plate number.
- `--tag [tag1, tag2]`
  Filter by tags.

## EXAMPLES

- To get VSP list vehicles with vehiclelist name 'Hotlist Vehicles' in CSV format with header:

```bash
brivo video vehicle list --name 'Hotlist Vehicles' --csv --header
```

#### Output

```csv
"license plate","access type","valid from","valid to","vehiclelist name"
"LHS7593","allow","","","Hotlist Vehicles"
"SMY5299","allow","","","Hotlist Vehicles"
"GZJ8668","allow","","","Hotlist Vehicles"
```

- To get VSP list vehicles with vehiclelist id '23j2j5' and user tags 'brivo' in CSV format with headers as long list:

```bash
brivo video vehicle list --id 'e705d1f9-4846-4c98-aa09-20b5e54b694f' -l --header  --tag 'brivo' --csv
```

#### Output

```csv
"license plate","access type","valid from","valid to","vehiclelist name","id","color","make","model","user tags","vehiclelist id"
"VPM1767","allow","","","Employee List","ff149647-7146-4dd1-ba6a-a55640f53f29","","","","emp_id,1028,company,brivo","e705d1f9-4846-4c98-aa09-20b5e54b694f"
"TKN9576","allow","","","Employee List","fc540121-cb52-4fd9-b9ce-bc3abd43a7e1","","","","emp_id,1007,company,brivo","e705d1f9-4846-4c98-aa09-20b5e54b694f"
```

- To get VSP list vehicles with vehiclelist name 'hotlist' and license plate number 'NJIFUI7' in CSV format with headers as long list:

```bash
brivo video vehicle list --name 'Hotlist Vehicles'  -l --header  --plate 'PSM1356' --csv
```

#### Output

```csv
"license plate","access type","valid from","valid to","vehiclelist name","id","color","make","model","user tags","vehiclelist id"
"PSM1356","allow","","","Hotlist Vehicles","f34478ea-46f5-4423-b5a0-23bbe5ad19f0","","","","","3539f639-00d1-4c6b-b1a7-c66954f4cb93"
```

### set

Update details of vehicles matching the given selectors.

#### DESCRIPTION

The `vehicle set` command allows you to update a specific setting for one or more vehicles within a
vehiclelist. You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (like `--plate`, `--access-type`, `--tag`) to target specific vehicles, and
`--vehiclelist-id`/`--vehiclelist-name` to specify which vehiclelist to update vehicles in.

#### Usage:

```
brivo video vehicle set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `access-type <access-type>`
  Set the access type (supported values: allow, deny).
- `valid-from <valid-from>`
  Set the date from which this record is valid (supported format: YYYYMMDDhhmmss.sss).
- `valid-to <valid-to>`
  Set the date up to which this record is valid (supported format: YYYYMMDDhhmmss.sss).
- `schedule <schedule>`
  Set the schedule (supported values: workHours, nonWorkHours, fullHours).
- `make <make>`
  Set the vehicle make.
- `model <model>`
  Set the vehicle model.
- `color <color>`
  Set the vehicle color.
- `tag <tags>`
  Set the vehicle tags.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--vehiclelist-id [id]`
  Specify id of the vehiclelist to update the vehicle from.
- `--vehiclelist-name [name]`
  Specify name of the vehiclelist to update the vehicle from.

#### Selectors:

- `--access-type [type1, type2]`
  Filter by access type (supported values: allow, deny).
- `--plate [plate]`
  Filter by license plate number (use `'*'` to apply to all vehicles).
- `--tag [tag1, tag2]`
  Filter by user tags.

#### EXAMPLES

```bash
# Set access type to 'allow' for a specific vehicle
brivo video vehicle set access-type allow --vehiclelist-name 'New_Vehicle list_1901' --plate 'QWERTY'

# Set access type to 'deny' for every vehicle tagged 'contractor' in a vehiclelist
brivo video vehicle set access-type deny --vehiclelist-name 'New_Vehicle list_1901' --tag 'contractor'

# Set the valid-from date for a specific vehicle
brivo video vehicle set valid-from '20260401000000.000' --vehiclelist-id 'a1b2c3d4-5678-90ab-cdef-1234567890ab' --plate 'QWERTY'

# Set the schedule for all vehicles with access type 'allow' and export results
brivo video vehicle set schedule workHours --vehiclelist-name 'New_Vehicle list_1901' --access-type 'allow' --csv --header

# Set access type to 'allow' for every vehicle in a vehiclelist
brivo video vehicle set access-type allow --vehiclelist-name 'New_Vehicle list_1901' --plate '*'
```

#### Output

When running a `vehicle set` command with `--csv` and `--header`, the output will be in CSV format.

**Successful Output Example:**

```csv
Updated vehicle for 1/1 vehicle

"Vehicle Id","Plate","Is Successful"
"d32c71fd-0b47-4da7-9716-e2cfca5e519f","QWERTY","yes"
```

**Error Output Example:**

```csv
Updated vehicle for 0/1 vehicle

"Vehicle Id","Plate","Is Successful","Error Reason"
"d32c71fd-0b47-4da7-9716-e2cfca5e519f","QWERTY","no","internal server error (response status: 500)"
```

#### NOTES:

- Either --vehiclelist-name or --vehiclelist-id option must be provided.
- At least one selector (--plate, --access-type, or --tag) must be provided.
- Use `--plate '*'` to apply a setting to all vehicles in the vehiclelist. This cannot be combined with other selectors.

---

# pos - Manage Point of Sale (POS) Events

## NAME

`pos` - manage and retrieve Point of Sale events.

## SYNOPSIS

```
brivo video pos [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `pos` command allows you to manage and retrieve POS events based on parameters such as time, transaction details, and site.

## COMMANDS

### listevents

Get point of sale (POS) events.

#### Usage:

```
brivo video pos listevents [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify events end time; ensure that the --start-time option is used.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--html`
  Generate chart in HTML file.
- `-s, --start-time [start time]`
  Specify events start time.

#### Selectors:

- `-b, --bill-number [bill number]`
  Filter by bill number.
- `--discount-max [discount max]`
  Filter by maximum discount.
- `--discount-min [discount min]`
  Filter by minimum discount.
- `-E, --employee-id [employee id]`
  Filter by employee ID.
- `-F, --flagged`
  Filter by flagged transactions.
- `--net-amount-max [net amount max]`
  Filter by maximum net amount.
- `--net-amount-min [net amount min]`
  Filter by minimum net amount.
- `--site [site name1, site name2]`
  Filter by site names associated with the camera.
- `--site-id [site id1, site id2]`
  Filter by site IDs associated with the camera.
- `-t, --transaction-type [transaction type]`
  Filter by type of the transaction.

#### Notes:

- If no start time or end time is specified, the retrieval period defaults to the last 24 hours.

#### Actions:

- If `--html` is specified, it generates a report of POS events.
- If not, it retrieves POS events and saves them according to the specified options.

## EXAMPLES

- To get POS events for a specific time frame:

```bash
brivo video pos listevents --start-time 2024-11-17T09:20:54.619+00:00 --end-time 2024-11-18T09:20:54.619+00:00
```

- To get flagged POS transactions:

```bash
brivo video pos listevents --flagged
```

---

# perftest - Execute Performance Tests

## NAME

`perftest` - execute performance tests.

## SYNOPSIS

```
brivo video perftest [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `perftest` command allows you to execute performance tests on various aspects of the platform.

## COMMAND

### preview

Get performance test results for preview images.

#### Usage:

```
brivo video perftest preview [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `-c, --count [count]`
  Specify number of previews to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify the end timestamp for analysis, this option requires --start-time to be specified.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `--fixed`
  Generate timestamps at fixed intervals (interval: 10000 ms).
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-s, --start-time [start time]`
  Specify the start timestamp for analysis.
- `--v1`
  Test performance of the V1 API.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- If no start time or end time is specified, the test interval will be last 30 days.
- If the specified time range exceeds the retention period of the camera, the test will be performed over the actual retention period of the camera.
- The following custom errors may appear in the `error reason` during preview testing:
  - Out of retention period - The requested timestamp is older than the camera’s configured retention period, so the video cannot be retrieved.
  - Time range too short - The provided time range is too small to generate valid timestamps for fetching video assets.
  - Failed to generate unique retry timestamp - The retry flow could not create a new timestamp that was different from the timestamps already used.

## EXAMPLES

- To test preview performance of all the cameras in an account for last 30 days:

```bash
brivo video perftest preview
```

- To test preview performance of all the cameras in a specific layout:

```bash
brivo video perftest preview --layout "layout1"
```

- To test preview performance of all the cameras in a specific site:

```bash
brivo video perftest preview --site "site1"
```

### assetlist

Get performance test results for asset list endpoint.

#### Usage:

```
brivo video perftest assetlist [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `-A, --asset-count [asset count]`
  Specify number of assets per list (default: 10).
- `--archiver`
  Display the archiver id.
- `-c, --count [count]`
  Specify number of asset lists to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify the end timestamp for analysis, this option requires --start-time to be specified.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `--fixed`
  Generate timestamps at fixed intervals (interval: 10000 ms).
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `-H, --headerinfo`
  Display response header info.
- `--header`
  Display column headers in the result.
- `-s, --start-time [start time]`
  Specify the start timestamp for analysis.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- If no start time or end time is specified, the test interval will be last 30 days.
- The following custom errors may appear in the `error reason` during assetlist testing:
  - Out of retention period - The requested timestamp is older than the camera’s configured retention period, so the video cannot be retrieved.
  - Time range too short - The provided time range is too small to generate valid timestamps for fetching video assets.
  - Failed to generate unique retry timestamp - The retry flow could not create a new timestamp that was different from the timestamps already used.

## EXAMPLES

- To test asset list performance of all the cameras in an account for last 30 days:

```bash
brivo video perftest assetlist
```

```bash
brivo video perftest assetlist --layout "layout1"
```

- To test asset list performance of all the cameras in a specific site:

```bash
brivo video perftest assetlist --site "site1"
```

### pngspan

Get performance test results for pngspan endpoint.

#### Usage:

```
brivo video perftest pngspan [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `--archiver`
  Display the archiver ID.
- `-c, --count [count]`
  Specify number of pngspans to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify the end timestamp for analysis, this option requires --start-time to be specified.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `--fixed`
  Generate timestamps at fixed intervals (interval: 10000 ms).
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `-H, --headerinfo`
  Display response header info.
- `--header`
  Display column headers in the result.
- `-s, --start-time [start time]`
  Specify the start timestamp for analysis.
- `--width [width]`
  Specify width of pngspan to be tested (default: 240).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- If no start time or end time is specified, the test interval will be last 30 days.
- If the specified time range exceeds the retention period of the camera, the test will be performed over the actual retention period of the camera.
- The following custom errors may appear in the `error reason` during pngspan testing:
  - Out of retention period - The requested timestamp is older than the camera’s configured retention period, so the video cannot be retrieved.
  - Time range too short - The provided time range is too small to generate valid timestamps for fetching video assets.
  - Failed to generate unique retry timestamp - The retry flow could not create a new timestamp that was different from the timestamps already used.

## EXAMPLES

- To test pngspan performance of all the cameras in an account for last 30 days:

```bash
brivo video perftest pngspan
```

- To test pngspan performance of all the cameras in a specific layout:

```bash
brivo video perftest pngspan --layout "layout1"
```

- To test pngspan performance of all the cameras in a specific site:

```bash
brivo video perftest pngspan --site "site1"
```

### live

Get performance test results for live video.

#### Usage:

```
brivo video perftest live [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `-c, --count [count]`
  Specify number of videos to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --length [length]`
  Specify the video duration for analysis (default: 10s).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- The following custom errors may appear in the `error reason` during live video testing:
  - Video URL is not available - The system could not retrieve a valid live video URL for the specified camera.
  - Live video failed to load within the estimated time to load the video (in seconds) - The live video stream did not start within the calculated timeout period.

## EXAMPLES

- To test live video performance of all the cameras in an account:

```bash
brivo video perftest live
```

- To test live video performance of all the cameras in a specific layout:

```bash
brivo video perftest live --layout "layout1"
```

- To test live video performance of all the cameras in a specific site:

```bash
brivo video perftest live --site "site1"
```

### livelatency

Get test results live video latency

#### Usage:

```
brivo video perftest livelatency [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `-c, --count [count]`
  Specify number of videos frames to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the file name to save the test results.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- The following custom errors may appear in the `error reason` during livelatency testing:
  - Video URL is not available - The system could not retrieve a valid live video URL for the specified camera.

## EXAMPLES

- To test live video latency of all the cameras in an account:

```bash
brivo video perftest livelatency
```

- To test live video latency of all the cameras in a specific bridge:

```bash
brivo video perftest livelatency --bridge-esn "<bridge_id>"
```

### historic

Get performance test results for history video.

#### Usage:

```
brivo video perftest historic [options] [selectors] [general options]
```

#### Options:

- `-a, --all-log`
  Display execution logs.
- `-c, --count [count]`
  Specify number of videos to be tested (default: 10).
- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-e, --end-time [end time]`
  Specify the end timestamp for analysis, this option requires --start-time to be specified.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `--fixed`
  Generate timestamps at fixed intervals.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --length [video length]`
  Specify the video duration for analysis (default: 10s).
- `--max-speed`
  Download and decode the video as fast as possible without simulating real-time playback. Use when measuring raw throughput; omit to measure realistic playback experience (default).
- `-s, --start-time [start time]`
  Specify the start timestamp for analysis.
- `--type [type]`
  Specify the video URL type to test (supported values: hls, mp4) (default: hls).

#### Selectors:

- `-b, --bridge [bridge1, bridge2]`
  Filter by bridges.
- `--bridge-esn [bridge esn1, bridge esn2]`
  Filter by bridge esns.
- `-C, --camera [camera1, camera2]`
  Filter by cameras.
- `--esn [esn1, esn2]`
  Filter by camera esns.
- `--layout [layout name1, layout name2]`
  Filter by layouts.
- `--layout-id [layout id1, layout id2]`
  Filter by layout ids.
- `--site [site name1, site name2]`
  Filter by sites.
- `--site-id [site id1, site id2]`
  Filter by site ids.
- `--status [status]`
  Filter by camera status.
- `-t, --tag [tag1, tag2]`
  Filter by tags.

#### Notes:

- If no start time or end time is specified, the test interval will be last 30 days.
- If the specified time range exceeds the retention period of the camera, the test will be performed over the actual retention period of the camera.
- The following custom errors may appear in the `error reason` during historic testing:
  - Out of retention period - The requested timestamp is older than the camera’s configured retention period, so the video cannot be retrieved.
  - Time range too short - The provided time range is too small to generate valid timestamps for fetching video assets.
  - Video URL not available for device ID - The system could not retrieve a valid video stream URL for the specified device/camera ID.
  - No video available for the specified duration - No recorded video exists for the requested time range.
  - No videos available with the specified duration - Videos exist in the time range but none are longer than the requested `--length`.
  - Video failed to load within the estimated time (in seconds) - The video stream did not load within the configured timeout period.
  - Measurement exceeded max total duration - The ffmpeg stream did not finish within the configured watchdog window; usually indicates a stalled or very slow network path.

## EXAMPLES

- To test history video performance of all the cameras in an account for last 30 days:

```bash
brivo video perftest historic
```

- To test history video performance of all the cameras in a specific layout:

```bash
brivo video perftest historic --layout "layout1"
```

- To test history video performance of all the cameras in a specific site:

```bash
brivo video perftest historic --site "site1"
```

- To test MP4 download performance for a specific camera:

```bash
brivo video perftest historic --esn "10101462" --type mp4
```

- To measure raw download throughput (no real-time playback simulation):

```bash
brivo video perftest historic --esn "10101462" --max-speed
```

## Example

- To get camera perftest livelatency for a camera in CSV format (with headers):

```bash
brivo video perftest livelatency --esn '10101462' --header --csv
```

#### Output:

```
account: Account_name(00244829)

running livelatency performance test for 10 samples on 1 cameras

tested camera test-camera-1 (1003d9df)... min: 5312.00ms, max: 9149.00ms, avg: 8464.40ms

perftest livelatency run on 1/1 cameras 10 samples each

"bridge","camera","status","minimum time (ms)","maximum time (ms)","average time (ms)","error reasons"
"420 AI - Parking Lot 1(1003bdcc)","Camera 01 - AVYCON AVC-NKV81M(10052bcb)","online","507.00","934.00","752.30","-"

```

---

# access - Manage Brivo Access

## NAME

`access` - manage Brivo Access resources.

## SYNOPSIS

```
brivo access|a [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access` command allows you to manage Brivo Access resources such as users and sites.

`a` is a short alias for `access` — both forms are equivalent:

```bash
brivo access user list
brivo a user list
```

## COMMANDS

- `customfield` - manage Brivo Access custom fields
- `emergencyscenarios` - manage Brivo Access emergency scenarios
- `group` - manage Brivo Access groups
- `panel` - manage Brivo Access panels
- `role` - manage Brivo Access roles
- `site` - manage Brivo Access sites
- `user` - manage Brivo Access users

---

## access emergencyscenarios - Manage Brivo Access Emergency Scenarios

## NAME

`access all emergencyscenarios` - manage and interact with Brivo Access emergency scenarios.

## SYNOPSIS

```
brivo access|a emergencyscenarios [COMMAND] [OPTIONS]
```

## DESCRIPTION

the `access emergencyscenarios` command allows you to manage Brivo Access emergency scenarios.

### list

list all emergency scenarios.

#### Usage:

```
brivo access|a emergencyscenarios list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  display details in CSV format.
- `--json`
  list details in JSON format.
- `-f, --file-name [file name]`
  specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  display details in CSV format in Google Sheets.
- `--header`
  display column headers in the result.
- `--include [value1, value2]`
  display only selected fields (replaces default output). Allowed values: `id`, `name`, `issued`.
- `-l, --long`
  display additional details including id, issue date, created and updated timestamps, threat level, device ids, and trigger ids.

#### Selectors:

- `--id [id1, id2]`
  filter by emergency scenario id. Accepts comma-separated values.
- `--name [name]`
  filter by emergency scenario name (partial match).

#### General Options:

- `-d, --debug`
  display detailed debug output.
- `-p, --prompt`
  prompt for Google Sheets configuration.

#### Actions:

- If `--long` is specified, display additional columns: Id, ThreatLevel, Device Ids, Trigger Ids, Issue Date, Created, and Updated.
- If `--include` is specified, display only the selected columns (replaces the default output).
- If `--csv` is specified, export emergency scenarios in CSV format.
- If `--google-sheet` is specified, export and upload emergency scenario data to Google Sheets.

## EXAMPLES

- To list all emergency scenarios:

```bash
brivo access emergencyscenarios list --header --csv
```

- To list emergency scenarios with full details:

```bash
brivo a emergencyscenarios list --long --header --csv
```

- To filter emergency scenarios by id:

```bash
brivo a emergencyscenarios list --id 12345
```

- To filter emergency scenarios by name:

```bash
brivo a emergencyscenarios list --name "fire drill"
```

- To display selected fields:

```bash
brivo a emergencyscenarios list --include id,name
```

---

## access customfield - Manage Brivo Access Custom Fields

## NAME

`access customfield` - manage and interact with Brivo Access custom fields.

## SYNOPSIS

```
brivo access|a customfield [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access customfield` command allows you to manage Brivo Access custom fields.

## COMMANDS

## COMMANDS

### list

List all Brivo Access custom fields.

#### Usage:

```
brivo access|a customfield list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display only selected fields (replaces default output). Allowed values: `id`, `name`, `type`.
- `-l, --long`
  Display additional details including display order and date format.

#### Selectors:

- `--id [id1, id2]`
  Filter by custom field id. Accepts comma-separated values.
- `--name [name]`
  Filter by custom field name (partial match).

#### General Options:

- `-d, --debug`
  Display detailed debug output.
- `-p, --prompt`
  Prompt for Google Sheets configuration.

#### Actions:

- If `--long` is specified, display additional columns: Display Order, Date Format. Date Format is `-` for fields that are not of type date.
- If `--include` is specified, display only the selected columns (replaces the default output). `--include` and `--long` cannot be used together; specifying both exits with an error.
- If `--csv` is specified, export custom fields in CSV format.
- If `--google-sheet` is specified, export and upload custom field data to Google Sheets.

## EXAMPLES

- To list all custom fields:

```bash
brivo access customfield list --header --csv
```

#### Output

```csv
"Id","Name","Type"
"927516","Job Title","text"
"925983","Floor Number","number"
"927544","Training Completion","date"
"927542","Employee Number","number"
"925984","Department","text"
"925985","Onboarding Date","date"
```

- To list custom fields with full details (display order and date format):

```bash
brivo a customfield list --long --header --csv
```

#### Output

```csv
"Id","Name","Type","Display Order","Date Format"
"927516","Job Title","text","1","-"
"925983","Floor Number","number","2","-"
"927544","Training Completion","date","3","MM/dd/yyyy"
"927542","Employee Number","number","4","-"
"925984","Department","text","5","-"
"925985","Onboarding Date","date","6","MM/dd/yyyy"
```

- To filter custom fields by id:

```bash
brivo a customfield list --id 927544,925985 --header --csv
```

#### Output

```csv
"Id","Name","Type"
"927544","Training Completion","date"
"925985","Onboarding Date","date"
```

- To filter custom fields by name (partial, case-insensitive match):

```bash
brivo a customfield list --name "number" --header --csv
```

#### Output

```csv
"Id","Name","Type"
"925983","Floor Number","number"
"927542","Employee Number","number"
```

- To display only specific fields:

```bash
brivo a customfield list --include id,name --header --csv
```

#### Output

```csv
"Id","Name"
"927516","Job Title"
"925983","Floor Number"
"927544","Training Completion"
"927542","Employee Number"
"925984","Department"
"925985","Onboarding Date"
```

- To export custom fields to a file:

```bash
brivo a customfield list --csv --header -f access-customfields.csv
```

### add

Add a new Brivo Access custom field.

#### Usage:

```
brivo access|a customfield add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify the custom field name.
- `--type [type]`
  Specify the custom field type. Supported values: `text`, `number`, `date`.

#### Options:

- `--date-format [date-format]`
  Specify the date format. Only valid with `--type date`. Supported values: `MM/dd/yyyy`, `dd/MM/yyyy`, `MM-dd-yyyy`. Default: `MM/dd/yyyy`.
- `--order [order]`
  Specify the display position of the custom field.

#### EXAMPLES

- To add a text field:

```bash
brivo a customfield add --name "Department" --type text --order 2
```

- To add a number field:

```bash
brivo a customfield add --name "Floor Number" --type number --order 1
```

- To add a date field with a specific format:

```bash
brivo a customfield add --name "Onboarding Date" --type date --date-format "dd/MM/yyyy"
```

- To add a date field using the default format (`MM/dd/yyyy`):

```bash
brivo a customfield add --name "Contract End" --type date
```

#### Output

**Successful Output Example:**

```text
successfully added the brivo access custom field: Department (id: 925984)
```

**Error Output Example:**

```text
error: invalid date format found. supported values: MM/dd/yyyy, dd/MM/yyyy, MM-dd-yyyy
```

---

### delete

Delete a Brivo Access custom field.

#### Usage:

```
brivo access|a customfield delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the id of the custom field to delete.
- `--name [name]`
  Specify the exact name of the custom field to delete

#### Notes:

- Either `--id` or `--name` is required, and they cannot be used together.

#### EXAMPLES

- To delete a custom field by id:

```bash
brivo a customfield delete --id 925985
```

- To delete a custom field by name:

```bash
brivo a customfield delete --name "Department"
```

#### Output

**Successful Output Example:**

```text
successfully deleted the brivo access custom field: Department (925985)
```

**Error Output Example:**

```text
error: multiple brivo access custom fields found with the same name, please use the id option
```

---

## access group - Manage Brivo Access Groups

## NAME

`access group` - manage and interact with Brivo Access groups.

## SYNOPSIS

```
brivo access|a group [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access group` command allows you to manage Brivo Access groups.

## COMMANDS

### add

Add a new Brivo Access group.

#### Usage:

```
brivo access|a group add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify the group name.

#### Options:

- `--antipassback-reset-time [time]`
  Set the time of day at which antipassback resets. Format: `HH:MM AM/PM` (e.g. `02:00 AM`).
- `--excluded-from-lockdown`
  Exclude this group from lockdown. Default: `false`.
- `--immune-to-antipassback`
  Make this group immune to antipassback. Default: `false`.
- `--keypad-unlock`
  Enable keypad unlock for this group. Default: `false`.

#### Actions:

- Creates the group via a GraphQL mutation.
- If any of `--keypad-unlock`, `--immune-to-antipassback`, or `--antipassback-reset-time` are provided, a second REST call updates those settings on the newly created group.
- If the settings update fails, the group is automatically deleted and an error is shown.

#### EXAMPLES

- To add a group with a name only:

```bash
brivo a group add --name "Staff"
```

#### Output

```
successfully added the brivo access group: Staff (Id: 24063584)
```

- To add a group excluded from lockdown:

```bash
brivo a group add --name "Visitors" --excluded-from-lockdown
```

- To add a group with full security settings:

```bash
brivo a group add --name "Admin" --keypad-unlock --immune-to-antipassback --excluded-from-lockdown --antipassback-reset-time "02:00 AM"
```

---

### list

List all Brivo Access groups.

#### Usage:

```
brivo access|a group list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display only selected fields (replaces default output). Allowed values: `id`, `name`.
- `-l, --long`
  Display additional group details including mobile pass users count, keypad unlock, immune to antipassback, excluded from lockdown, and antipassback reset time. Ignored when `--include` is used.

#### Selectors:

- `--id [id1, id2]`
  Filter by group id (comma-separated).
- `--name [name]`
  Filter by group name (partial match).

#### Actions:

- If `--long` is specified, display additional columns: Mobile Pass Users Count, Keypad Unlock, Immune To Antipassback, Excluded From Lockdown, Antipassback Reset Time.
- If `--include` is specified, display only the selected columns (overrides default output; `--long` is ignored).
- If `--csv` is specified, export groups in CSV format.
- If `--google-sheet` is specified, export and upload group data to Google Sheets.

#### EXAMPLES

- To list all groups:

```bash
brivo access group list --header --csv
```

#### Output

```csv
"Id","Name","Active Users","Total Users","Created"
"20044292","Staff","2","2","2026-05-13T10:37:14.003Z"
"20044293","Visitors","1","1","2026-05-13T10:37:14.003Z"
```

- To list groups with full security details:

```bash
brivo a group list --long --header --csv
```

#### Output

```csv
"Id","Name","Active Users","Total Users","Created","Mobile Pass Users Count","Keypad Unlock","Immune To Antipassback","Excluded From Lockdown","Antipassback Reset Time"
"20044292","Staff","2","2","2026-05-13T10:37:14.003Z","0","no","no","no","02:00 AM"
```

- To filter groups by name:

```bash
brivo a group list --name "Staff"
```

- To filter groups by id:

```bash
brivo a group list --id 20044292,20044293
```

- To display only specific fields:

```bash
brivo a group list --include id,name
```

- To export groups to a file:

```bash
brivo a group list --csv --header -f access-groups.csv
```

---

### set

Update group settings.

#### DESCRIPTION

The `access group set` command allows you to update a specific field for a Brivo Access group.
Use selectors (`--id`, `--name`) to target the group(s) to update.

#### Usage:

```
brivo access|a group set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <group-name>`
  Set the group name.
- `antipassback-reset-time <time>`
  Set the antipassback reset time. Format: `HH:MM AM/PM` (e.g. `02:00 AM`).
- `keypad-unlock`
  Enable or disable keypad unlock (`--enable` / `--disable`).
- `immune-to-antipassback`
  Enable or disable immune to antipassback (`--enable` / `--disable`).
- `excluded-from-lockdown`
  Enable or disable excluded from lockdown (`--enable` / `--disable`).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.
- `--enable`
  Enable the setting (required for: excluded-from-lockdown, immune-to-antipassback, keypad-unlock; cannot be used with `--disable`).
- `--disable`
  Disable the setting (required for: excluded-from-lockdown, immune-to-antipassback, keypad-unlock; cannot be used with `--enable`).

#### Selectors:

- `--id [id1, id2]`
  Filter by group id (comma-separated; use `'*'` to apply to all groups).
- `--name [name]`
  Filter by group name (partial match).

#### EXAMPLES

```bash
# Rename a group by id
brivo access group set name "Staff Team" --id 20044292

# Rename all groups matching a name filter
brivo a group set name "Staff Team" --name "Staff"

# Rename all groups
brivo a group set name "All Staff" --id '*'

# Disable excluded from lockdown for multiple groups
brivo a group set excluded-from-lockdown --disable --id 20044292,20044293

# Set the antipassback reset time
brivo a group set antipassback-reset-time "02:00 AM" --id 20044292
```

#### Output

**Successful Output Example:**

```csv
"Group Id","Group Name","Is Successful"
"20044292","Staff Team","yes"
```

**Error Output Example:**

```csv
"Group Id","Group Name","Is Successful","Error Reason"
"20044292","Staff Team","no","not found (response status: 404)"
```

---

### delete

Delete a Brivo Access group.

#### Usage:

```
brivo access|a group delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id(s) of the group(s) to delete (comma-separated).
- `--name [name]`
  Specify name of the group to delete (single group only).

#### EXAMPLES

- To delete a group by id:

```bash
brivo a group delete --id 20044292
```

- To delete a group by name:

```bash
brivo a group delete --name "Staff"
```

#### Output

**Successful Output Example:**

```
successfully deleted the brivo access group: Staff (20044292)
```

**Error Output Example:**

```
error: unable to delete the brivo access group: not found (status: 404)
```

---

## access panel - Manage Brivo Access Panels

## NAME

`access panel` - manage and interact with Brivo Access control panels.

## SYNOPSIS

```
brivo access|a panel [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access panel` command allows you to list Brivo Access control panels.

## COMMANDS

### list

List all Brivo Access panels.

#### Usage:

```
brivo access|a panel list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display only selected fields (replaces default output). Allowed values: `id`, `name`.
- `-l, --long`
  Display additional details including last contact, serial number and activated at.

#### Selectors:

- `--id [id1, id2]`
  Filter by panel id. Accepts comma-separated values.
- `--name [name]`
  Filter by panel name (partial match).

#### General Options:

- `-d, --debug`
  Display detailed debug output.
- `-p, --prompt`
  Prompt for Google Sheets configuration.

#### Actions:

- If `--long` is specified, display additional columns: Last Contact, Serial Number, Activated At.
- If `--include` is specified, display only the selected columns (overrides default output; `--long` is ignored).
- If `--csv` is specified, export panels in CSV format.
- If `--google-sheet` is specified, export and upload panel data to Google Sheets.

## EXAMPLES

- To list all panels:

```bash
brivo access panel list --header --csv
```

#### Output

```csv
"Id","Name","Status","Model"
"68197402","CLI-test","connected","300 2-Door"
```

- To list panels with full details:

```bash
brivo a panel list --long --header --csv
```

#### Output

```csv
"Id","Name","Status","Model","Last Contact","Serial Number","Activated At"
"68197402","CLI-test","connected","300 2-Door","2026-09-09T08:51:47.025Z","VPB-X5-YYYVB","2026-05-07T13:07:50.759Z"
```

- To filter panels by id:

```bash
brivo a panel list --id 68197402
```

- To filter panels by name:

```bash
brivo a panel list --name "CLI-test"
```

- To display only specific fields:

```bash
brivo a panel list --include id,name
```

- To export panels to a file:

```bash
brivo a panel list --csv --header -f access-panels.csv
```

---

## access user - Manage Brivo Access Users

## NAME

`access user` - manage and interact with Brivo Access users.

## SYNOPSIS

```
brivo access|a user [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access user` command allows you to manage Brivo Access users and export user data in various formats.

## COMMANDS

### add

Add a new Brivo Access user.

#### Usage:

```
brivo access|a user add [options] [general options]
```

#### Required Options:

- `--first-name [first name]`
  Specify first name.
- `--last-name [last name]`
  Specify last name.

#### Options:

- `--group-id [id1, id2]`
  Specify ids of the groups to assign the user to.
- `--group-name [name1, name2]`
  Specify names of the groups to assign the user to.
- `--home-email [email1, email2]`
  Specify home email addresses.
- `--home-phone [number1, number2]`
  Specify home phone numbers.
- `--middle-name [middle name]`
  Specify middle name.
- `--mobile-email [email1, email2]`
  Specify mobile email addresses.
- `--mobile-phone [number1, number2]`
  Specify mobile phone numbers.
- `--other-email [email1, email2]`
  Specify other email addresses.
- `--other-phone [number1, number2]`
  Specify other phone numbers.
- `--work-email [email1, email2]`
  Specify work email addresses.
- `--work-phone [number1, number2]`
  Specify work phone numbers.

#### EXAMPLES

- To add a new user:

```bash
brivo access user add --first-name 'cli' --last-name 'user'
```

- To add a new user with work and home emails:

```bash
brivo a user add --first-name 'cli' --last-name 'user' --work-email 'cli@gmail.com' --home-email 'cli.home@gmail.com'
```

- To add a new user and assign them to groups by name:

```bash
brivo a user add --first-name 'cli' --last-name 'user' --group-name 'Staff, Admin'
```

#### Output

**Successful Output Example:**

```text
successfully added the brivo access user: cli user (id: 23870391)
successfully assigned the brivo access user to the group: Staff (333), Admin (444)
```

**Error Output Example:**

```text
error: unable to add the brivo access user: the resource already exists (status: 409)
```

---

### list

List all Brivo Access users.

#### Usage:

```
brivo access|a user list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display details of users, including id, suspended status, phone numbers, group ids and custom fields.

#### Selectors:

- `--id [id1, id2]`
  Filter by id.
- `--first-name [first name]`
  Filter by first name.
- `--last-name [last name]`
  Filter by last name.

## EXAMPLES

- To list all users:

```bash
brivo access user list --header --csv
```

#### Output

```csv
"first name","middle name","last name","emails","groups"
"John","-","Doe","work: user@example.com","Staff"
"Kavya","-","KS","-","-"
```

- To list all users with full details, including custom fields:

```bash
brivo a user list --long --header --csv
```

#### Output

```csv
"first name","middle name","last name","emails","groups","id","is suspended","phone numbers","group id","Department","Employee Code"
"John","-","Doe","work: user@example.com","Staff","4831201","no","work: 5551234567","1001","Security","E-1042"
"Kavya","-","KS","-","-","4831202","yes","-","-","-","-"
```

- To search users by first name:

```bash
brivo a user list --first-name "John"
```

- To filter users by id:

```bash
brivo a user list --id 4831201,4831202
```

- To export users to a file:

```bash
brivo a user list --csv -f access-users.csv
```

### Note:

- Custom fields are displayed only when `--long` is used.
- Each unique custom field appears as a separate column.
- Missing custom field values are displayed as `-`

---

### set

Update user details.

#### DESCRIPTION

The `access user set` command allows you to update a specific field for a Brivo Access user.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (`--id`, `--first-name`, `--last-name`) to target the user to update.

#### Usage:

```
brivo access|a user set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `first-name <first-name>`
  Set the first name.
- `last-name <last-name>`
  Set the last name.
- `middle-name <middle-name>`
  Set the middle name.
- `work-email <work-email>`
  Set the work email addresses.
- `home-email <home-email>`
  Set the home email addresses.
- `mobile-email <mobile-email>`
  Set the mobile email addresses.
- `other-email <other-email>`
  Set the other email addresses.
- `work-phone <work-phone>`
  Set the work phone numbers.
- `home-phone <home-phone>`
  Set the home phone numbers.
- `mobile-phone <mobile-phone>`
  Set the mobile phone numbers.
- `other-phone <other-phone>`
  Set the other phone numbers.
- `group-id <group-id>`
  Assign to group by id.
- `group-name <group-name>`
  Assign to group by name.
- `custom-field <value>`
  Update a custom field value by field id or name.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--id [id1, id2]`
  Filter by id (use '\*' to apply to all users).
- `--first-name [first name]`
  Filter by first name.
- `--last-name [last name]`
  Filter by last name.

#### EXAMPLES

```bash
# Rename a user's first name
brivo access user set first-name 'Jane' --id 4831201

# Set the last name for every user
brivo a user set last-name 'Doe' --id '*'

# Set a user's last name
brivo a user set last-name 'Smith' --first-name 'Jane' --last-name 'Doe'

# Replace a user's work email addresses
brivo a user set work-email 'jane@example.com' --id 4831201

# Replace a user's mobile phone numbers
brivo a user set mobile-phone '5551234567' --id 4831201

# Replace a user's groups with just "Admin"
brivo a user set group-name 'Admin' --id 4831201

# Update a custom field by field id
brivo a user set custom-field '2345' --field-id 925426 --id 83236832

# Update a custom field by field name
brivo a user set custom-field '2345' --field-name 'Employee ID' --id 83236832
```

#### Output

**Successful Output Example:**

```csv
"user id","full name","is successful"
"4831201","Jane Doe","yes"
```

**Error Output Example:**

```csv
"user id","full name","is successful","error reason"
"4831201","Jane Doe","no","not found (response status: 404)"
```

### Note:

- Email/phone parameters (`work-email`, `home-email`, `mobile-email`, `other-email`, `work-phone`,
  `home-phone`, `mobile-phone`, `other-phone`) replace only the addresses/numbers of that specific type - other types (e.g. setting `home-email` doesn't affect `work-email`) are left untouched. Each parameter accepts a comma-separated list to set multiple addresses/numbers of that type at once.
- `group-id`/`group-name` replace group membership: the user ends up in exactly the specified group(s), and any existing group memberships not specified are removed.
- `custom-field` requires either `--field-id` or `--field-name` to identify which custom field to update.
- `--id '*'` cannot be combined with `--first-name` or `--last-name`.

---

### delete

Delete a Brivo Access user.

#### Usage:

```
brivo access|a user delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the user to delete.
- `--email [email]`
  Specify email of the user to delete.

#### Examples

- To delete a user by id:

```bash
brivo a user delete --id 4831201
```

- To delete a user by email:

```bash
brivo a user delete --email user@example.com
```

#### Output

**Successful Output Example:**

```text
successfully deleted the brivo access user: John Doe (4831201)
```

**Error Output Example:**

```text
error: unable to delete the brivo access user: not found (status: 404)
```

---

## access role - Manage Brivo Access Roles

## NAME

`access role` - manage Brivo Access roles.

## SYNOPSIS

```
brivo access|a role [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access role` command allows you to list, add, update, and delete Brivo Access roles. Roles control which features and permissions an administrator has within Brivo Access.

Some roles are built-in default roles maintained by Brivo (`Is Default: yes`) - their permission sets are locked and cannot be modified or deleted. Only custom roles (`Is Default: no`) can be updated or deleted.

## COMMANDS

### add

Add a new Brivo Access role.

#### Usage:

```
brivo access|a role add [options] [general options]
```

#### Options:

- `--name [name]`
  Specify the name of the role. (required)
- `--permissions [permissions]`
  Specify permissions as comma-separated values. (required)
  Supported permissions: `createSite`, `editSite`, `deleteSite`, `viewSite`, `eventTrackerTable`, `journal`, `snapshotLogView`, `viewDevices`, `unlockDoors`, `overrideDoors`, `setSchedule`, `setIntrusion`, `viewLiveVideoCustomLayout`, `viewLiveVideoAllSite`, `createLayout`, `editLayout`, `deleteLayout`, `viewRecordedVideo`, `classicReport`, `viewUsers`, `createUser`, `editUserProfiles`, `assignCredentials`, `editUserGroups`, `deleteUser`, `viewGroups`, `createGroup`, `editGroupDetails`, `editGroupPermissions`, `deleteGroup`, `viewBadgeTemplate`, `createBadgeTemplate`, `editBadgeTemplate`, `deleteBadgeTemplate`, `printBadge`, `viewCredentials`, `addCredentials`, `deleteCredentials`, `viewUnknownCards`, `viewNotifications`, `createNotification`, `updateNotification`, `deleteNotification`, `configSchedules`, `configNotifications`, `configCustomFields`, `manageApplications`, `viewAdmins`, `createAdmin`, `editAdminProfiles`, `editAdminRoles`, `editAdminAssignments`, `deleteAdmin`, `viewRoles`, `createRole`, `editRole`, `deleteRole`, `createLockdownScenario`, `editLockdownScenario`, `deleteLockdownScenario`, `initiateLockdown`, `clearLockdown`, `viewAccountSettings`, `updateAccountSettings`, `acceptInvitation`, `linkGroup`, `readSchedules`, `writeSchedules`, `viewHolidays`, `editHolidays`, `viewDashboard`, `createDashboard`, `editDashboard`, `deleteDashboard`, `viewReport`, `runReport`, `createReport`, `editReport`, `deleteReport`
- `--description [description]`
  Specify a description for the role.

### delete

Delete a Brivo Access role by id or name.

> **Note:** Only custom roles can be deleted. Default roles (`Is Default: yes`) cannot be deleted.

#### Usage:

```
brivo access|a role delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify the id of the role to delete.
- `--name [name]`
  Specify the name of the role to delete.

#### Actions:

- Exactly one of `--id` or `--name` must be provided.
- If `--name` matches multiple roles, the command errors and prompts you to use `--id` instead.

### list

List all Brivo Access roles.

#### Usage:

```
brivo access|a role list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheet.
- `--header`
  Display column headers in the result.
- `--include [value1, value2]`
  Display only selected fields. Allowed values: `id`, `name`, `description`.
- `-l, --long`
  Display additional role details including id and permissions.

#### Selectors:

- `--id [id1, id2]`
  Filter by role id.
- `--name [name]`
  Filter by role name (partial match).

#### Actions:

- If `--long` is specified, display additional columns: Id, Permissions.
- If `--include` is specified, display only the selected columns.
- If `--csv` is specified, export roles in CSV format.
- If `--google-sheet` is specified, export and upload role data to Google Sheets.

### set

Update role settings.

#### DESCRIPTION

The `access role set` command allows you to update a specific field for a Brivo Access role.
Use selectors (`--id`, `--name`) to target the role(s) to update.

> **Note:** Only custom roles can be updated. Default roles (`Is Default: yes`) are silently skipped.

#### Usage:

```
brivo access|a role set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <role-name>`
  Set the role name.
- `description <description>`
  Set the role description.
- `permissions <permissions>`
  Replace the role's full permission set with the specified comma-separated values (same supported values as `add --permissions`).

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--id [id1, id2]`
  Filter by role id (comma-separated; use `'*'` to apply to all custom roles).
- `--name [name]`
  Filter by role name (partial match).

#### EXAMPLES

```bash
# Rename a role by id
brivo access role set name "Security Viewer" --id 103200

# Update permissions for a role by name
brivo a role set permissions "viewDevices,unlockDoors,viewUsers" --name "Security Viewer"

# Apply the same permissions to all custom roles
brivo a role set permissions "viewDevices,viewUsers" --id '*'

# Update a role's description
brivo a role set description "Read-only access to devices and users" --id 103200
```

#### Output

**Successful Output Example:**

```csv
"Role Id","Role Name","Is Successful"
"103200","Security Viewer","yes"
```

**Error Output Example:**

```csv
"Role Id","Role Name","Is Successful","Error Reason"
"103200","Security Viewer","no","Error Occurred: ConflictError: Role name already exists for the account"
```

## EXAMPLES

- To add a new role:

```bash
brivo access role add --name "Security Viewer" --permissions "viewDevices,viewUsers,viewGroups"
```

- To add a role with a description:

```bash
brivo access role add --name "Badge Admin" --description "Manages badging templates" --permissions "viewBadgeTemplate,createBadgeTemplate,editBadgeTemplate,printBadge"
```

- To delete a role by id:

```bash
brivo access role delete --id 103200
```

- To delete a role by name:

```bash
brivo access role delete --name "Security Admin"
```

- To list all roles:

```bash
brivo access role list --header --csv
```

#### Output

```csv
"Name","Description","Is Default"
"Super Administrator","Can edit other administrators","yes"
"Administrator","Regular administrator","yes"
"CLI test","Test Role","no"
```

- To list roles with full permission details:

```bash
brivo a role list --long --header --csv
```

#### Output

```csv
"Name","Description","Is Default","Id","Permissions"
"Administrator","Regular administrator","yes","3","evtTrackerTable,journal,snapshotLogView,devicesViewDevices,..."
"CLI test","Test Role","no","102127","viewSite,userViewUsers,..."
```

- To filter roles by name:

```bash
brivo a role list --name "Admin"
```

- To filter roles by id:

```bash
brivo a role list --id '102127,102128'
```

- To display only specific fields:

```bash
brivo a role list --include 'id,name'
```

- To export roles to a file:

```bash
brivo a role list --csv --header -f access-roles.csv
```

---

## access site - Manage Brivo Access Sites

## NAME

`access site` - manage and interact with Brivo Access sites.

## SYNOPSIS

```
brivo access|a site [COMMAND] [OPTIONS]
```

## DESCRIPTION

The `access site` command allows you to manage Brivo Access sites and export site data in various formats.

## COMMANDS

### add

Add a new Brivo Access site.

#### Usage:

```
brivo access|a site add [options] [general options]
```

#### Required Options:

- `--name [name]`
  Specify site name.
- `--address [address]`
  Specify street address.
- `--city [city]`
  Specify city.
- `--state [state]`
  Specify state.
- `--country [country]`
  Specify country.
- `--postal-code [postal-code]`
  Specify postal code.
- `--time-zone [time-zone]`
  Specify time zone.

#### Options:

- `--apartment [apartment]`
  Specify apartment or suite.

#### EXAMPLES

- To add a new site:

```bash
brivo access site add --name 'Eagle Eye Bangalore' --address '1600 Amphitheatre Parkway' --apartment 'Suite 100' --city 'Mountain View' --state 'CA' --postal-code '94043' --country 'United States' --time-zone 'US/Mountain'
brivo a site add --name 'Eagle Eye Bangalore' --address '1600 Amphitheatre Parkway' --city 'Mountain View' --state 'CA' --postal-code '94043' --country 'United States' --time-zone 'US/Mountain'
```

#### Output

**Successful Output Example:**

```text
successfully added the brivo access site: Eagle Eye Bangalore (id: 23775497)
```

**Error Output Example:**

```text
error: unable to add the brivo access site: the resource already exists (status: 409)
```

---

### list

List all Brivo Access sites.

#### Usage:

```
brivo access|a site list [options] [selectors] [general options]
```

#### Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in google sheet.
- `--header`
  Display column headers in the result.
- `-l, --long`
  Display details of sites including id, street address and timezone.

#### Selectors:

- `--id [id]`
  Filter by site id.
- `--name [name]`
  Filter by site name (partial match).

#### Actions:

- If `--csv` is specified, export sites in CSV format.
- If `--google-sheet` is specified, export and upload site data to Google Sheets.
- If `--long` is specified, display additional columns: id, street address and timezone.

## EXAMPLES

- To list all sites in CSV format:

```bash
brivo access site list --csv --header
brivo a site list --csv --header
```

#### Output

```csv
"name","city","state","country","postal code"
"Main Office","Austin","TX","US","78701"
```

- To list sites with full details:

```bash
brivo a site list --long --header --csv
```

#### Output

```csv
"name","city","state","country","postal code","id","street address 1","street address 2","timezone"
"Main Office","Austin","TX","US","78701","23754529","123 Main St","-","US/Central"
```

- To search sites by name:

```bash
brivo a site list --name "Main Office"
```

- To filter by site id:

```bash
brivo a site list --id 23754529
```

- To export sites to a file:

```bash
brivo a site list --csv -f access-sites.csv
```

### set

Update site settings.

#### DESCRIPTION

The `access site set` command allows you to update a specific field for a Brivo Access site.
You can specify the setting to change as `<parameter>`, and the new value as `<value>`.
Use selectors (`--id`, `--name`) to target the site to update.

#### Usage:

```
brivo access|a site set [parameter] [value] [options] [selectors] [general options]
```

#### Parameters:

- `name <site-name>`
  Set the site name.
- `address <address>`
  Set the street address.
- `apartment <apartment>`
  Set the apartment or unit number.
- `city <city>`
  Set the city.
- `state <state>`
  Set the state.
- `country <country>`
  Set the country.
- `postal-code <postal-code>`
  Set the postal code.
- `time-zone <time-zone>`
  Set the time zone.

#### Common Options:

- `--csv`
  Display details in CSV format.
- `--json`
  List details in JSON format.
- `-f, --file-name [file name]`
  Specify the name of the file where the output will be saved.
- `-g, --google-sheet`
  Display details in CSV format in Google Sheets.
- `--header`
  Display column headers in the result.

#### Selectors:

- `--id [id]`
  Filter by site id.
- `--name [name]`
  Filter by site name.

#### EXAMPLES

```bash
# Rename a site
brivo access site set name 'Main Office' --id 23754529

# Set the street address for a site
brivo a site set address '123 Main St' --name 'Main Office'

# Set the apartment/unit number for a site
brivo a site set apartment 'Suite 200' --id 23754529

# Set the city for a site
brivo a site set city 'Austin' --id 23754529

# Set the state for a site
brivo a site set state 'TX' --id 23754529

# Set the country for a site
brivo a site set country 'US' --id 23754529

# Set the postal code for a site
brivo a site set postal-code '78701' --id 23754529

# Set the time zone for a site
brivo a site set time-zone 'US/Central' --id 23754529
```

#### Output

**Successful Output Example:**

```csv
"site id","site name","is successful"
"23754529","Main Office","yes"
```

**Error Output Example:**

```csv
"site id","site name","is successful","error reason"
"23754529","Main Office","no","not found (response status: 404)"
```

---

### delete

Delete a Brivo Access site.

#### Usage:

```
brivo access|a site delete [options] [general options]
```

#### Options:

- `--id [id]`
  Specify id of the site to delete.
- `--name [name]`
  Specify name of the site to delete.

#### Examples

- To delete a site by id:

```bash
brivo a site delete --id 23754529
```

- To delete a site by name:

```bash
brivo a site delete --name "Main Office"
```

#### Output

**Successful Output Example:**

```text
successfully deleted the brivo access site: Main Office (23754529)
```

**Error Output Example:**

```text
error: unable to delete the brivo access site: not found (status: 404)
```

---

# googleconfig - Update Google Configuration Options

## NAME

`googleconfig` - update configuration options for Google settings.

## SYNOPSIS

```
brivo video googleconfig update <option name> <value>
```

## DESCRIPTION

The `googleconfig` command allows you to update specific configuration options related to Google settings.

#### Usage:

```
brivo video googleconfig [options] [command]
```

## COMMANDS

### update

Update Google config option values.

#### Usage:

```
brivo video googleconfig update [options] <option name> <value>
```

#### Arguments:

- `<option name>`
  The name of the configuration option that needs to be updated.

- `<value>`
  The new value for the specified option. This value is parsed as a JSON string.

#### Action:

The action processes the provided option name and value, parsing the value as JSON and updating the Google configuration file accordingly.

## EXAMPLES

To update a Google configuration option:

```bash
brivo video googleconfig update "api_key" "your_api_key_value"
```

# For Google Sheets commands

#### Generate Credentials for accessing Google Sheets and Google Drive

[Google Cloud Console](https://console.cloud.google.com/)

The credentials required depends on the type of data, platform, and access methodology of your app.

#### Create a service account

1. Open the Google Cloud console.

[Google Cloud Console](https://console.cloud.google.com/)

2. At the top-left, click Menu menu > IAM & Admin > Service Accounts.
3. Click Create service account.
4. Fill in the service account details, then click Create and continue.
5. Optional: Assign roles to your service account to grant access to your Google Cloud project's resources.
6. Click Continue.
7. Optional: Enter users or groups that can manage and perform actions with this service account.
8. Click Done.

### Service account

Use this credential to authenticate as a robot service account or to access resources on behalf of Google Workspace or Cloud Identity users through domain-wide delegation.

#### Create credentials for a service account

You need to obtain credentials in the form of a public/private key pair. These credentials are used by your code to authorize service account actions within your app.

#### To obtain credentials for your service account:

1. Open the Google Cloud console.

[Google Cloud Console](https://console.cloud.google.com/)

2. At the top-left, click Menu menu > IAM & Admin > Service Accounts.
3. Select your service account.
4. Click Keys > Add keys > Create new key.
5. Select JSON, then click Create.
   Your new public/private key pair is generated and downloaded to your machine as a new file. This file is the only copy of this key.
6. Click Close.

#### Drive Folder ID

A folder ID can be extracted from its URL. For example, the folder ID in the URL https://drive.google.com/drive/folders/ABCDE12345 is `ABCDE12345`.

#### Grant Editor permission to access the Google Drive folder

Grant permission to your client email in your Google Drive folder.
Client email is the email that you get while initializing the project in the Google Cloud console.

### IMPORTANT:

#### Enable GoogleSheet API and Google Drive APIs

1. Open APIS and Services page

[APIS and Services](https://console.cloud.google.com/apis)

2. Navigate to API Library

[API Library](https://console.cloud.google.com/apis/library)

3. Search for Google Drive API

[Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com)

4. Enable Google Drive API by clicking on the `ENABLE` button

5. Search for Google Sheets API

[Google Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com)

6. Enable Google Sheets API by clicking on the `ENABLE` button

### Note:

While executing Google Sheets commands, if you encounter any error messages like:

```
 errors: [
    {
      message: 'Google Sheets API has not been used in project 886039128663 before or it is disabled. Enable it by visiting https://console.developers.google.com/apis/api/sheets.googleapis.com/overview?project=886039128663 then retry. If you enabled this API recently, wait a few minutes for the action to propagate to our systems and retry.',
      domain: 'usageLimits',
      reason: 'accessNotConfigured',
      extendedHelp: 'https://console.developers.google.com'
    }
  ]

```

This error indicates that you are not `enabled` Google Sheets API for your service account.

```
errors: [
   {
     message: 'Google Drive API has not been used in project 886039128663 before or it is disabled. Enable it by visiting https://console.developers.google.com/apis/api/drive.googleapis.com/overview?project=886039128663 then retry. If you enabled this API recently, wait a few minutes for the action to propagate to our systems and retry.',
     domain: 'usageLimits',
     reason: 'accessNotConfigured',
     extendedHelp: 'https://console.developers.google.com'
   }
 ]

```

This error indicates that you are not `enabled` Google Drive API for your service account.

To fix the same, please follow the steps above for enabling GoogleSheet API and Google Drive API

#### Setting Google Configuration

The .een/static_config.json file that gets created while logging in using the CLI has the following values:

- "serviceAccountPrivateKey": "your private key"
- "serviceAccountClientEmail": "your client email"
- "driveFolderID": "google drive folder id"

The serviceAccountPrivateKey and serviceAccountClientEmail can be found in your downloaded file, you get while doing the step 5 in obtaining the credentials for your service account.

Replace these values with your credentials, you will be able to get the Google Sheets commands working.

#### To update the Google config values, you can also use the command:

```
brivo video googleconfig update <name> -- <value>
```

Example:

```
brivo video googleconfig update "driveFolderID" -- "1giou_ghlihbZyUpwCx"
```

---

### Output Formats and Options

#### Using `--include` to Select Fields

Many commands support the `--include` option to display only specific fields in the output. This allows you to customize the data returned for easier parsing and processing.

**Examples:**

```bash
# Get only camera ESNs in camera list
brivo video camera list --include 'esn'

# Get only bridge ESNs in bridge list
brivo video bridge list --include 'esn'
```

When using the `--include` option, only the specified fields will be returned in the output.

---

#### Output Formats

The Brivo CLI tool supports three main output formats. By default, headers are hidden in all formats unless `--header` is specified.

1. **Table Format (Default)**
   Human-readable output in a table format.

   ```bash
   # Table output (headers hidden)
   brivo video camera list

   # Table output with headers
   brivo video camera list --header
   ```

2. **CSV Format**
   Comma-separated values for data processing.

   ```bash
   # CSV output without headers
   brivo video camera list --csv

   # CSV output with headers
   brivo video camera list --csv --header
   ```

3. **Google Sheets Format**
   Uploads the output to a Google Sheet in your configured Google account.

   ```bash
   # Google Sheets output without headers
   brivo video camera list --google-sheet

   # Google Sheets output with headers
   brivo video camera list --google-sheet --header
   ```

---

#### Prompt Handling (`--prompt` option)

The `--prompt` option adds confirmation prompts during command execution for safety-critical operations, such as overwriting files.

**Example:**

```bash
# File overwrite prompt
brivo video camera list --csv --file-name cameras.csv --prompt
# Output: File 'cameras.csv' already exists. Overwrite? (y/N):
```

---

#### Error Handling

All error messages are printed to stderr, and successful data is printed to stdout, making it easy to parse and process results in scripts.

---

#### API Versions

The Brivo video CLI tool supports two API versions:

- **v3 API (Default):** All commands use v3 APIs by default (recommended).
- **v1 API (Legacy):** Some commands support the legacy v1 API using the `--v1` option (deprecated).

**Commands Supporting `--v1`:**

- `auth login`
- `perftest preview`

---

#### Available Status Values (Brivo video)

**Camera status for v1:**

- Camera online
- Stream attached
- Camera on
- Camera recording
- Camera sending previews
- Camera located
- Camera not supported
- Camera configuration in process
- Camera needs ONVIF password
- Camera available but not yet attached
- Internal status
- Camera error
- Reserved
- Invalid state
- Camera streaming
- Camera registered

**Device status for v3 (camera, bridge, etc.):**

- online
- deviceOffline
- invalidCredentials
- bridgeOffline
- off
- offline
- error
- unknown

---

#### Important Note about Comma-Separated Values:

When passing multiple values separated by commas to any option, always use **single quotes** to prevent shell interpretation issues.

**Correct:**:

```bash
brivo video camera list --esn 'cam1,cam2,cam3'
brivo video bridge list --site 'Site A,Site B,Site C'
brivo video user list --include 'email,firstname,lastname'
```

**Avoid:**:

```bash
brivo video camera list --esn cam1,cam2,cam3          # May not work - shell splits on commas
brivo video camera list --esn "cam1,cam2,cam3"        # May work but can cause issues in some cases
```

### Available timezones

- "Africa/Abidjan"
- "Africa/Accra"
- "Africa/Addis_Ababa"
- "Africa/Algiers"
- "Africa/Asmara"
- "Africa/Asmera"
- "Africa/Bamako"
- "Africa/Bangui"
- "Africa/Banjul"
- "Africa/Bissau"
- "Africa/Blantyre"
- "Africa/Brazzaville"
- "Africa/Bujumbura"
- "Africa/Cairo"
- "Africa/Casablanca"
- "Africa/Ceuta"
- "Africa/Conakry"
- "Africa/Dakar"
- "Africa/Dar_es_Salaam"
- "Africa/Djibouti"
- "Africa/Douala"
- "Africa/El_Aaiun"
- "Africa/Freetown"
- "Africa/Gaborone"
- "Africa/Harare"
- "Africa/Johannesburg"
- "Africa/Juba"
- "Africa/Kampala"
- "Africa/Khartoum"
- "Africa/Kigali"
- "Africa/Kinshasa"
- "Africa/Lagos"
- "Africa/Libreville"
- "Africa/Lome"
- "Africa/Luanda"
- "Africa/Lubumbashi"
- "Africa/Lusaka"
- "Africa/Malabo"
- "Africa/Maputo"
- "Africa/Maseru"
- "Africa/Mbabane"
- "Africa/Mogadishu"
- "Africa/Monrovia"
- "Africa/Nairobi"
- "Africa/Ndjamena"
- "Africa/Niamey"
- "Africa/Nouakchott"
- "Africa/Ouagadougou"
- "Africa/Porto-Novo"
- "Africa/Sao_Tome"
- "Africa/Timbuktu"
- "Africa/Tripoli"
- "Africa/Tunis"
- "Africa/Windhoek"
- "America/Adak"
- "America/Anchorage"
- "America/Anguilla"
- "America/Antigua"
- "America/Araguaina"
- "America/Argentina/Buenos_Aires"
- "America/Argentina/Catamarca"
- "America/Argentina/ComodRivadavia"
- "America/Argentina/Cordoba"
- "America/Argentina/Jujuy"
- "America/Argentina/La_Rioja"
- "America/Argentina/Mendoza"
- "America/Argentina/Rio_Gallegos"
- "America/Argentina/Salta"
- "America/Argentina/San_Juan"
- "America/Argentina/San_Luis"
- "America/Argentina/Tucuman"
- "America/Argentina/Ushuaia"
- "America/Aruba"
- "America/Asuncion"
- "America/Atikokan"
- "America/Atka"
- "America/Bahia"
- "America/Bahia_Banderas"
- "America/Barbados"
- "America/Belem"
- "America/Belize"
- "America/Blanc-Sablon"
- "America/Boa_Vista"
- "America/Bogota"
- "America/Boise"
- "America/Buenos_Aires"
- "America/Cambridge_Bay"
- "America/Campo_Grande"
- "America/Cancun"
- "America/Caracas"
- "America/Catamarca"
- "America/Cayenne"
- "America/Cayman"
- "America/Chicago"
- "America/Chihuahua"
- "America/Coral_Harbour"
- "America/Cordoba"
- "America/Costa_Rica"
- "America/Creston"
- "America/Cuiaba"
- "America/Curacao"
- "America/Danmarkshavn"
- "America/Dawson"
- "America/Dawson_Creek"
- "America/Denver"
- "America/Detroit"
- "America/Dominica"
- "America/Edmonton"
- "America/Eirunepe"
- "America/El_Salvador"
- "America/Ensenada"
- "America/Fort_Nelson"
- "America/Fort_Wayne"
- "America/Fortaleza"
- "America/Glace_Bay"
- "America/Godthab"
- "America/Goose_Bay"
- "America/Grand_Turk"
- "America/Grenada"
- "America/Guadeloupe"
- "America/Guatemala"
- "America/Guayaquil"
- "America/Guyana"
- "America/Halifax"
- "America/Havana"
- "America/Hermosillo"
- "America/Indiana/Indianapolis"
- "America/Indiana/Knox"
- "America/Indiana/Marengo"
- "America/Indiana/Petersburg"
- "America/Indiana/Tell_City"
- "America/Indiana/Vevay"
- "America/Indiana/Vincennes"
- "America/Indiana/Winamac"
- "America/Indianapolis"
- "America/Inuvik"
- "America/Iqaluit"
- "America/Jamaica"
- "America/Jujuy"
- "America/Juneau"
- "America/Kentucky/Louisville"
- "America/Kentucky/Monticello"
- "America/Knox_IN"
- "America/Kralendijk"
- "America/La_Paz"
- "America/Lima"
- "America/Los_Angeles"
- "America/Louisville"
- "America/Lower_Princes"
- "America/Maceio"
- "America/Managua"
- "America/Manaus"
- "America/Marigot"
- "America/Martinique"
- "America/Matamoros"
- "America/Mazatlan"
- "America/Mendoza"
- "America/Menominee"
- "America/Merida"
- "America/Metlakatla"
- "America/Mexico_City"
- "America/Miquelon"
- "America/Moncton"
- "America/Monterrey"
- "America/Montevideo"
- "America/Montreal"
- "America/Montserrat"
- "America/Nassau"
- "America/New_York"
- "America/Nipigon"
- "America/Nome"
- "America/Noronha"
- "America/North_Dakota/Beulah"
- "America/North_Dakota/Center"
- "America/North_Dakota/New_Salem"
- "America/Ojinaga"
- "America/Panama"
- "America/Pangnirtung"
- "America/Paramaribo"
- "America/Phoenix"
- "America/Port-au-Prince"
- "America/Port_of_Spain"
- "America/Porto_Acre"
- "America/Porto_Velho"
- "America/Puerto_Rico"
- "America/Punta_Arenas"
- "America/Rainy_River"
- "America/Rankin_Inlet"
- "America/Recife"
- "America/Regina"
- "America/Resolute"
- "America/Rio_Branco"
- "America/Rosario"
- "America/Santa_Isabel"
- "America/Santarem"
- "America/Santiago"
- "America/Santo_Domingo"
- "America/Sao_Paulo"
- "America/Scoresbysund"
- "America/Shiprock"
- "America/Sitka"
- "America/St_Barthelemy"
- "America/St_Johns"
- "America/St_Kitts"
- "America/St_Lucia"
- "America/St_Thomas"
- "America/St_Vincent"
- "America/Swift_Current"
- "America/Tegucigalpa"
- "America/Thule"
- "America/Thunder_Bay"
- "America/Tijuana"
- "America/Toronto"
- "America/Tortola"
- "America/Vancouver"
- "America/Virgin"
- "America/Whitehorse"
- "America/Winnipeg"
- "America/Yakutat"
- "America/Yellowknife"
- "Antarctica/Casey"
- "Antarctica/Davis"
- "Antarctica/DumontDUrville"
- "Antarctica/Macquarie"
- "Antarctica/Mawson"
- "Antarctica/McMurdo"
- "Antarctica/Palmer"
- "Antarctica/Rothera"
- "Antarctica/South_Pole"
- "Antarctica/Syowa"
- "Antarctica/Troll"
- "Antarctica/Vostok"
- "Arctic/Longyearbyen"
- "Asia/Aden"
- "Asia/Almaty"
- "Asia/Amman"
- "Asia/Anadyr"
- "Asia/Aqtau"
- "Asia/Aqtobe"
- "Asia/Ashgabat"
- "Asia/Ashkhabad"
- "Asia/Atyrau"
- "Asia/Baghdad"
- "Asia/Bahrain"
- "Asia/Baku"
- "Asia/Bangkok"
- "Asia/Barnaul"
- "Asia/Beirut"
- "Asia/Bishkek"
- "Asia/Brunei"
- "Asia/Calcutta"
- "Asia/Chita"
- "Asia/Choibalsan"
- "Asia/Chongqing"
- "Asia/Chungking"
- "Asia/Colombo"
- "Asia/Dacca"
- "Asia/Damascus"
- "Asia/Dhaka"
- "Asia/Dili"
- "Asia/Dubai"
- "Asia/Dushanbe"
- "Asia/Famagusta"
- "Asia/Gaza"
- "Asia/Harbin"
- "Asia/Hebron"
- "Asia/Ho_Chi_Minh"
- "Asia/Hong_Kong"
- "Asia/Hovd"
- "Asia/Irkutsk"
- "Asia/Istanbul"
- "Asia/Jakarta"
- "Asia/Jayapura"
- "Asia/Jerusalem"
- "Asia/Kabul"
- "Asia/Kamchatka"
- "Asia/Karachi"
- "Asia/Kashgar"
- "Asia/Kathmandu"
- "Asia/Katmandu"
- "Asia/Khandyga"
- "Asia/Kolkata"
- "Asia/Krasnoyarsk"
- "Asia/Kuala_Lumpur"
- "Asia/Kuching"
- "Asia/Kuwait"
- "Asia/Macao"
- "Asia/Macau"
- "Asia/Magadan"
- "Asia/Makassar"
- "Asia/Manila"
- "Asia/Muscat"
- "Asia/Nicosia"
- "Asia/Novokuznetsk"
- "Asia/Novosibirsk"
- "Asia/Omsk"
- "Asia/Oral"
- "Asia/Phnom_Penh"
- "Asia/Pontianak"
- "Asia/Pyongyang"
- "Asia/Qatar"
- "Asia/Qostanay"
- "Asia/Qyzylorda"
- "Asia/Rangoon"
- "Asia/Riyadh"
- "Asia/Saigon"
- "Asia/Sakhalin"
- "Asia/Samarkand"
- "Asia/Seoul"
- "Asia/Shanghai"
- "Asia/Singapore"
- "Asia/Srednekolymsk"
- "Asia/Taipei"
- "Asia/Tashkent"
- "Asia/Tbilisi"
- "Asia/Tehran"
- "Asia/Tel_Aviv"
- "Asia/Thimbu"
- "Asia/Thimphu"
- "Asia/Tokyo"
- "Asia/Tomsk"
- "Asia/Ujung_Pandang"
- "Asia/Ulaanbaatar"
- "Asia/Ulan_Bator"
- "Asia/Urumqi"
- "Asia/Ust-Nera"
- "Asia/Vientiane"
- "Asia/Vladivostok"
- "Asia/Yakutsk"
- "Asia/Yangon"
- "Asia/Yekaterinburg"
- "Asia/Yerevan"
- "Atlantic/Azores"
- "Atlantic/Bermuda"
- "Atlantic/Canary"
- "Atlantic/Cape_Verde"
- "Atlantic/Faeroe"
- "Atlantic/Faroe"
- "Atlantic/Jan_Mayen"
- "Atlantic/Madeira"
- "Atlantic/Reykjavik"
- "Atlantic/South_Georgia"
- "Atlantic/St_Helena"
- "Atlantic/Stanley"
- "Australia/ACT"
- "Australia/Adelaide"
- "Australia/Brisbane"
- "Australia/Broken_Hill"
- "Australia/Canberra"
- "Australia/Currie"
- "Australia/Darwin"
- "Australia/Eucla"
- "Australia/Hobart"
- "Australia/LHI"
- "Australia/Lindeman"
- "Australia/Lord_Howe"
- "Australia/Melbourne"
- "Australia/NSW"
- "Australia/North"
- "Australia/Perth"
- "Australia/Queensland"
- "Australia/South"
- "Australia/Sydney"
- "Australia/Tasmania"
- "Australia/Victoria"
- "Australia/West"
- "Australia/Yancowinna"
- "Brazil/Acre"
- "Brazil/DeNoronha"
- "Brazil/East"
- "Brazil/West"
- "CET"
- "CST6CDT"
- "Canada/Atlantic"
- "Canada/Central"
- "Canada/Eastern"
- "Canada/Mountain"
- "Canada/Newfoundland"
- "Canada/Pacific"
- "Canada/Saskatchewan"
- "Canada/Yukon"
- "Chile/Continental"
- "Chile/EasterIsland"
- "Cuba"
- "EET"
- "EST"
- "EST5EDT"
- "Egypt"
- "Eire"
- "Etc/GMT"
- "Etc/GMT+0"
- "Etc/GMT+1"
- "Etc/GMT+10"
- "Etc/GMT+11"
- "Etc/GMT+12"
- "Etc/GMT+2"
- "Etc/GMT+3"
- "Etc/GMT+4"
- "Etc/GMT+5"
- "Etc/GMT+6"
- "Etc/GMT+7"
- "Etc/GMT+8"
- "Etc/GMT+9"
- "Etc/GMT-0"
- "Etc/GMT-1"
- "Etc/GMT-10"
- "Etc/GMT-11"
- "Etc/GMT-12"
- "Etc/GMT-13"
- "Etc/GMT-14"
- "Etc/GMT-2"
- "Etc/GMT-3"
- "Etc/GMT-4"
- "Etc/GMT-5"
- "Etc/GMT-6"
- "Etc/GMT-7"
- "Etc/GMT-8"
- "Etc/GMT-9"
- "Etc/GMT0"
- "Etc/Greenwich"
- "Etc/UCT"
- "Etc/UTC"
- "Etc/Universal"
- "Etc/Zulu"
- "Europe/Amsterdam"
- "Europe/Andorra"
- "Europe/Astrakhan"
- "Europe/Athens"
- "Europe/Belfast"
- "Europe/Belgrade"
- "Europe/Berlin"
- "Europe/Bratislava"
- "Europe/Brussels"
- "Europe/Bucharest"
- "Europe/Budapest"
- "Europe/Busingen"
- "Europe/Chisinau"
- "Europe/Copenhagen"
- "Europe/Dublin"
- "Europe/Gibraltar"
- "Europe/Guernsey"
- "Europe/Helsinki"
- "Europe/Isle_of_Man"
- "Europe/Istanbul"
- "Europe/Jersey"
- "Europe/Kaliningrad"
- "Europe/Kiev"
- "Europe/Kirov"
- "Europe/Lisbon"
- "Europe/Ljubljana"
- "Europe/London"
- "Europe/Luxembourg"
- "Europe/Madrid"
- "Europe/Malta"
- "Europe/Mariehamn"
- "Europe/Minsk"
- "Europe/Monaco"
- "Europe/Moscow"
- "Europe/Nicosia"
- "Europe/Oslo"
- "Europe/Paris"
- "Europe/Podgorica"
- "Europe/Prague"
- "Europe/Riga"
- "Europe/Rome"
- "Europe/Samara"
- "Europe/San_Marino"
- "Europe/Sarajevo"
- "Europe/Saratov"
- "Europe/Simferopol"
- "Europe/Skopje"
- "Europe/Sofia"
- "Europe/Stockholm"
- "Europe/Tallinn"
- "Europe/Tirane"
- "Europe/Tiraspol"
- "Europe/Ulyanovsk"
- "Europe/Uzhgorod"
- "Europe/Vaduz"
- "Europe/Vatican"
- "Europe/Vienna"
- "Europe/Vilnius"
- "Europe/Volgograd"
- "Europe/Warsaw"
- "Europe/Zagreb"
- "Europe/Zaporozhye"
- "Europe/Zurich"
- "Factory"
- "GB"
- "GB-Eire"
- "GMT"
- "GMT+0"
- "GMT-0"
- "GMT0"
- "Greenwich"
- "HST"
- "Hongkong"
- "Iceland"
- "Indian/Antananarivo"
- "Indian/Chagos"
- "Indian/Christmas"
- "Indian/Cocos"
- "Indian/Comoro"
- "Indian/Kerguelen"
- "Indian/Mahe"
- "Indian/Maldives"
- "Indian/Mauritius"
- "Indian/Mayotte"
- "Indian/Reunion"
- "Iran"
- "Israel"
- "Jamaica"
- "Japan"
- "Kwajalein"
- "Libya"
- "MET"
- "MST"
- "MST7MDT"
- "Mexico/BajaNorte"
- "Mexico/BajaSur"
- "Mexico/General"
- "NZ"
- "NZ-CHAT"
- "Navajo"
- "PRC"
- "PST8PDT"
- "Pacific/Apia"
- "Pacific/Auckland"
- "Pacific/Bougainville"
- "Pacific/Chatham"
- "Pacific/Chuuk"
- "Pacific/Easter"
- "Pacific/Efate"
- "Pacific/Enderbury"
- "Pacific/Fakaofo"
- "Pacific/Fiji"
- "Pacific/Funafuti"
- "Pacific/Galapagos"
- "Pacific/Gambier"
- "Pacific/Guadalcanal"
- "Pacific/Guam"
- "Pacific/Honolulu"
- "Pacific/Johnston"
- "Pacific/Kiritimati"
- "Pacific/Kosrae"
- "Pacific/Kwajalein"
- "Pacific/Majuro"
- "Pacific/Marquesas"
- "Pacific/Midway"
- "Pacific/Nauru"
- "Pacific/Niue"
- "Pacific/Norfolk"
- "Pacific/Noumea"
- "Pacific/Pago_Pago"
- "Pacific/Palau"
- "Pacific/Pitcairn"
- "Pacific/Pohnpei"
- "Pacific/Ponape"
- "Pacific/Port_Moresby"
- "Pacific/Rarotonga"
- "Pacific/Saipan"
- "Pacific/Samoa"
- "Pacific/Tahiti"
- "Pacific/Tarawa"
- "Pacific/Tongatapu"
- "Pacific/Truk"
- "Pacific/Wake"
- "Pacific/Wallis"
- "Pacific/Yap"
- "Poland"
- "Portugal"
- "ROC"
- "ROK"
- "Singapore"
- "Turkey"
- "UCT"
- "US/Alaska"
- "US/Aleutian"
- "US/Arizona"
- "US/Central"
- "US/East-Indiana"
- "US/Eastern"
- "US/Hawaii"
- "US/Indiana-Starke"
- "US/Michigan"
- "US/Mountain"
- "US/Pacific"
- "US/Pacific-New"
- "US/Samoa"
- "UTC"
- "Universal"
- "W-SU"
- "WET"
- "Zulu"

## Environment variables

<a name="environment-variables"></a>

1. `API_KEY` - \*Deprecated

   - Creation: To get an `API_KEY` you will need an account. You can either use your existing account or create a Developer Account.

     - Existing account: You can create the key under your Account Settings.
     - Developer account: You will have to verify your email address first to create your Developer Account. Expect to get an email with a shortcut to create the `API_KEY`. Click on the shortcut link to create your `API_KEY` and get started writing some code.
