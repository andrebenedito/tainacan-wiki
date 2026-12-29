# Exporters

With Tainacan you can export your collections or your Taxonomies (Controlled Vocabularies) to a CSV spreadsheet file.

## Export your collection to a CSV file

> Note: The exporter also generates spreadsheets in XLSX (Excel) format. Since version 1.0.3, the export also includes items with the "Pending" status. Export processes are followed on the "Processes" page (see [Activities](/activities#background-processes)).

1. Go to the *WordPress Dashboard*:

   ![WordPress login screen, with the username and password fields](/_assets/images/exportador_01-en.png)

2. In the left sidebar, click Tainacan:

   ![Select Tainacan](/_assets/images/exportador_02-en.png)

3. In the "Repository" side menu, click "Exporters":

   ![Select Exporters](/_assets/images/exportador_03-en.png)

4. Choose the "CSV" option:

   ![Select CSV](/_assets/images/exportador_04-en.png)

5. On this page you can set the following CSV parameters:

   ![Setting up the CSV exporter](/_assets/images/exportador_05-en.png)

   a. **"CSV Delimiter"**: the character used to separate each column in your CSV (e.g. , or ;);

   b. **"Multivalued metadata delimiter"**: the character used to separate each value inside a cell with multiple values (e.g. ||). Note that the target metadatum must accept multiple values;

   c. **"Enclosure"**: the character that wraps the content of each cell in your CSV (e.g. ");

   d. **"Origin collection"**: the collection you want to export;

   e. **"Mapping"**: Tainacan lets you map your metadata to the Dublin Core standard. In this option you set whether previously mapped metadata should come with the standard's markers;

   f. **"Send me an email when done."**: This process may take some time. Check this option to get an e-mail when the process is complete. You can also follow the process status on the "Processes" page.

   > Note: the screen also has the "Include metadata section name" option, which adds to the file the name of the section of each metadatum.

6. After making the settings, click "Run". You will be taken to the **Processes** screen, where you can follow the progress of the process. This screen shows all processes already run in this installation, from the most recent to the oldest. When the process is complete, open the process row with the arrow to see the **Log file** and, in case of errors, the **Error Log file**.

   ![Processes](/_assets/images/exportador_06-en.png)

   a. **Action type**: name of the running or finished action, in this case "CSV Exporter";

   b. **"Progress"**: percentage of the action completed;

   c. **"Queued on"**: date the action entered the queue;

   d. **Target collection**: collection being exported;

   e. **"Exported by"**: user responsible for the export;

   f. **"Log file"**: access to the export log file;

   g. **"Last processed on"**: date of the last update of the export process.

   h. **"Download"**: when the process ends, the system makes the "csv" file available for download; just click the link.

7. At the end of the process, open the process row with the arrow and click the "Download" link to download the file:

   ![Download](/_assets/images/exportador_07-en.png)

## Exporting controlled vocabularies

1. Go to the WordPress dashboard;

   ![WordPress login screen, with the username and password fields](/_assets/images/exportador_01-en.png)

2. In the left sidebar, click "Tainacan";

   ![Select Tainacan](/_assets/images/exportador_02-en.png)

3. In the "Repository" side menu, click "Exporters";

   ![Select Exporters](/_assets/images/exportador_03-en.png)

4. Choose the "Vocabulary CSV" option;

   ![Select Vocabulary CSV](/_assets/images/exportador_116-en.png)

5. On this page you can set the following CSV parameters:

   ![Setting up the Vocabulary CSV exporter](/_assets/images/exportador_117-en.png)

   a. **"CSV Delimiter"**: the character used to separate each column in your CSV (e.g. , or ;);

   b. **"Source Taxonomy"**: the taxonomy you want to export;

   c. **"Send me an email when done."**: This process may take some time. Check this option to get an e-mail when the process is complete. You can also follow the process status on the "Processes" page.

6. After setting the parameters, click "Run". You will be taken to the "Processes" screen, where you can follow the progress of the process. This screen shows all processes already run in this installation, from the most recent to the oldest. When the process is complete, open the process row with the arrow to see the "Log file" and, in case of errors, the "Error Log file";

   ![Processes](/_assets/images/exportador_118-en.png)

   a. **Action type**: name of the running or finished action, in this case "Vocabulary CSV Exporter";

   b. **"Progress"**: percentage of the action completed;

   c. **"Queued on"**: date the action entered the queue;

   d. **Target taxonomy**: taxonomy being exported;

   e. **"Log file"**: access to the export log file;

   f. **"Last processed on"**: date of the last update of the export process;

   g. **"Download"**: when the process ends, the system makes the "csv" file available for download; just click the link.

7. At the end of the process, open the process row with the arrow and click the "Download" link to download the file.

   ![Download](/_assets/images/exportador_119-en.png)