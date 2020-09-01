# OpenMBEE Connector for Capella Guide

## Contents

*   [Getting Started](1_gettingstarted/1_gettingstarted.html)
*   [User's Guide](2_userguide/2_userguide.html)
*   [Limitations / Known Issues](3_knownissues/3_limitations_knownissues.html)

## Getting Started

The OpenMBEE connector for Capella allows :

*   Managing different connections to many MMS repositories
*   Creating and deleting organizations/projects/branches
*   Exporting data to an MMS repository
*   Importing data from an MMS repository

## User's Guide

This user's guide provides information related to the connector usage.

### Contents

*   [Export wizard](21_export_wizard.html)
*   [Import wizard](22_import_wizard.html)
*   [Repositories view](23_repositories_view.html)

### Export wizard

The export wizard is accessible through the main menu **File / Export...**

Then, within the proposed list, select the item **MMS / Capella Project to MMS**

![Export wizard](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/export-wizard1.png "Export wizard")

Then, within the proposed list, select the project that will be exported to MMS

![Export wizard](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/export-wizard2.png "Export wizard")

Then, follow the sequence described below:

1.  Fill-in the **MMS server URL** and its related credentials
2.  Click on the button **Load organizations**, to validate the connection and load the organizations
3.  Then, select how the project will be exported :
    1.  If **New** is selected, the project will be exported to a new MMS project with the given **Name** and a new generated **ID**
    2.  If **Update** is selected, the project will be exported to the selected existing **MMS Project** and the selected existing **Ref (branch)**
4.  An optional commit message can be filled-in
5.  Then, click on the button **Finish**, to perform the export

![Export wizard](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/export-wizard3.png "Export wizard")

### Import wizard

The import wizard is accessible through the main menu **File / Import...**

Then, within the proposed list, select the item **MMS / Capella Project from MMS**

![Import wizard](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/import-wizard1.png "Import wizard")

Then, follow the sequence described below:

1.  Fill-in the **MMS server URL** and its related credentials
2.  Click on the button **Load organizations**, to validate the connection and load the organizations
3.  Then, select which project has to be imported :
    1.  From which **Organization**
    2.  From which **Project**
    3.  From which **Ref (branch)**
    4.  From which **Commit**
4.  Then, click on the button **Finish**, to perform the import

![Import wizard](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/import-wizard2.png "Import wizard")

### Repositories view

The repositories view is accessible through the main menu **Window / Show View / Other...**

Then, within the proposed list, select the item **MMS / MMS Repositories**

![Repositories view](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/repositories-view1.png "Repositories view")

Then, the following **MMS Repositories** view shall be added to your perspective

![Repositories view](https://github.com/labs4capella/mms-capella/blob/master/plugins/com.thalesgroup.mde.openmbee.connector.mms.doc/images/repositories-view2.png "Repositories view")

This **MMS Repositories** view provides the following services :

*   Create / Delete a set of **Connections**, to different MMS Repositories (toolbar button)
*   Create / Delete an **Organization** within a given MMS Repository (contextual menu)
*   Create / Delete a **Project** within a given organization (contextual menu)
*   Create / Delete a new **Ref (branch)** within a given project (contextual menu)
*   Create / Delete a **Ref (branch)** from a given commit (contextual menu)
*   **Import a project** from a given commit (contextual menu)

## Limitations / Known Issues

### Limitations

*   To be completed.

### Known Issues

*   To be completed.
