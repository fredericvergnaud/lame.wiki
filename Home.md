# Presentation

L@ME is a free software for processing and analyzing electronic messages, developed in JAVA under Eclipse.

It allows you to:

* Open locally (directories of) electronic messages (formats: EML, EMLX, MBX, MBX, MBOX, MBOXRD) or download messages located on a PhpBB forum or import forums / topics messages from an [Extractify json file](https://github.com/fredericvergnaud/extractify).
* View and obtain data for each message, author and discussion.
* Group discussions according to several parameters: the characters of the subject using Levenshtein's distance, the number of days between two similar subjects or the number of messages between two similar subjects.
* Clean up authors and topics of messages.
* Split and merge lists according to different parameters.
* Export messages in CSV format according to different parameters.
* Obtain general statistics on the complete list or certain periods of the list: follow-up date, number of speakers during the follow-up period, number of speakers having sent a single message, number of messages during the follow-up period, number of subjects during the follow-up period, average number of messages per speaker and per month, average number of different speakers per subject, average number of messages per subject.
* Obtain statistics on the dominant speakers of the complete list or certain periods of the list (based on a modifiable multiplier parameter of the participation intensity that sets a threshold above which a speaker is said to be "dominant"): who is the dominant speaker and how many messages has he sent (and percentage of the complete list), number of dominant speakers (and percentage of the complete list), number of small speakers (and percentage of the complete list), number of messages sent by the dominant speakers (and percentage of the complete list).
* Obtain statistics on the collective subjects of the complete list or of certain periods of the list (according to a modifiable multiplier parameter of the average number of messages per conversation - and if necessary the average number of speakers per conversation - which sets a threshold above which a conversation is called "collective subject"): number of collective topics (and percentage of total number of topics), number of messages in the collective topics (and percentage of total number of messages), percentage of messages from the dominant speaker in the collective topics, percentage of messages from the dominant speakers in the collective topics, percentage of messages from the small speakers in the collective topics, number of small speakers participating in collective subjects, list of collective subject launchers, number of collective subject launchers, percentage of dominant speakers launching collective subjects (in relation to the total number of launchers and in relation to the total number of dominant speakers), percentage of collective subjects launched by the dominant speaker, percentage of collective subjects launched by the small speakers.

What it doesn't do: everything else!

# Required environment

* JAVA 8
* Windows, Mac or Linux platform
* Internet access (for forum messages)

# Download

 1. Go to [Releases](https://github.com/fredericvergnaud/lame/releases) to download the latest version (jar file)
 2. Double click the jar file to execute L@ME
 
# Execution

L@ME is delivered as a JAVA .jar executable file (until better...)

* Execute with the default memory value of the JVM (Java Virtual Machine) set to 256 MB

 Double-click on the file to execute it.
 
* Execution with an increase in the memory of the JVM

 In Console mode, execute the command line :
 
    `java -Xmx512m -jar L@ME_beta_1.x.x.jar`
    
where `512` is the size in MB of the JVM memory. You can therefore increase it as you wish, depending on the RAM installed on your computer.

# Usage

A default L@ME sequence takes place in the following chronological order:

* Project: New
* Project: Add a list
* List: Add messages
* List: Analyze

## Details of the main functions

### Create a new project

Do `Project/New` to create a new folder/project that you have previously named. A window for adding a list then opens automatically

To create a new project, do `Project/New` :

![Create a project](http://www.csi.mines-paristech.fr/lame/seq1-1_en.jpg)

A `New project` window opens : enter the project name then click on `Save`:

![Create a project](http://www.csi.mines-paristech.fr/lame/seq1-2_en.jpg)

### Add a new list to the project

Do `Project / Add a list` to give a name to a new list. A window for adding messages and then analyzing them will then open automatically.

To add a new list, do `Project/Add a list`:

![Add a list](http://www.csi.mines-paristech.fr/lame/seq2-0_en.jpg)

A `Add a list` window opens : enter the list name then click on `OK`:

![Add a list](http://www.csi.mines-paristech.fr/lame/seq2-1_en.jpg)

### Adding messages to an existing list

Go to the list to which you want to add messages, then click List / Add messages to add messages to this list. An analysis window then opens automatically.

To add messages to a list, select a list then do `List/Add messages`:

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-0_en.jpg)

A `Add messages` window opens : select messages type you want to add then click on `OK`

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-1_en.png)

In the case of messages from a Mailbox located on your computer, select the directory containing the messages then click on `Open`:

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-2_en.jpg)

In the case of messages from an online bulletin board, check and fill in the required fields, then enter the bulletin board adress containing the messages. Then click on `OK`:

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-4_en.jpg)

In the case of messages from an Extractify scrapping, select the file containing the json data then click on `Open`:

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-4-2_en.png)

Here is the result after adding new messages :

![Adding messages to an existing list](http://www.csi.mines-paristech.fr/lame/seq3-5_en.jpg)

### Analyze an existing list

Position yourself on the list you want to analyze, then press List/Analyze to launch the analysis settings window.

To obtain the statistics dashboard, do `List/Analysis`:

![Analyze an existing list](http://www.csi.mines-paristech.fr/lame/seq4-0_en.jpg)

A `List statistical calculation` window opens :
* The `multiplier coefficient of prominent speakers selection` multiplies the average of the individual intensities (number of messages ÷ absolute value of the duration of participation in months) to set the selection threshold for prominent speakers.
* The `multiplier coefficient of collective subjects selection` multiplies the average number of messages per discussion to set the selection threshold for collective subjects.
* If you check `Include the number of differents speakers per discussion in the calculation of collective subjects`, the same coefficient is applied to the average number of speakers per discussion to set the selection threshold for collective subjects.

![Analyze an existing list](http://www.csi.mines-paristech.fr/lame/seq4-1_en.jpg)

The result of the analysis of the list is displayed in the tab `Dashboard`:

![Analyze an existing list](http://www.csi.mines-paristech.fr/lame/seq4-2_en.jpg)
![Analyze an existing list](http://www.csi.mines-paristech.fr/lame/seq4-3_en.jpg)

### Other functions

Actions on messages

* Group messages (useful for emails, inoperative for forum messages because the function is subject-based): from the menu `List/Group messages`.
  * The `parameter in days` determines the maximum number of days below which messages with the same subject will be placed in the same conversation.
  * The `parameter in messages` determines the maximum number of messages below which messages with the same subject will be placed in the same conversation.
  * The `Levenshtein Distance` determines the number of different characters between two subjects below which they will be placed in the same conversation. This parameter is in addition to the previous ones and cannot be used alone. 
* Remove messages / create a list from a selection of messages: on the `List structure` tab, click on `Message table` at the top right. Select messages and then click on the `Select` button at the bottom left of the table.
* Cleaning (useful for emails, inoperative for forum messages because the function is based on Yahoo! discussion list identifiers) automatic / manual / or by speaker correspondence file: from the menu `Messages/Clean/Speakers`.
  * The automatic cleaning function automatically calculates the name matches to be performed based on identifiers that are specific to Yahoo! mailing lists: GroupPost, Profile and emails.
  * The manual cleaning function allows you to classify speakers according to their Yahoo! list identifiers by clicking on the table headers. Then double-click on a name in the `New name` column. You can then give a new name to the selected speaker and apply this change to that single speaker, or to all speakers who have the same GroupPost, Profile or email based on the previously sorted column.
  * The cleaning function by mapping table allows you to apply a file of name mappings to the speakers in the list. It is sufficient to first create an Excel file of two columns, with in the first column the old name, and in the second column the new name. Then export the Excel file in CSV format and import it into L@ME. 
* Automatic / manual cleaning of topics: from the menu "Messages/Clean/Subjects
  * Automatic subject cleaning identifies the brackets in the subjects.
  * Manual topic cleaning allows you to delete any words in the topics of the messages in the list. 

Actions on the lists

* Change the name of a list: double-click on the list to be modified in the list browser at the top middle of the list.
* Split list(s): Select a list, then from the menu do `List/Split` and select the parameter `Date` or `Speaker`. In the first case, L@ME will create as many lists as there are days/months/years ago in the list tracking. In the second case, a new list will be created containing the messages of the selected speaker
* Delete, Merge list(s): from the menu `Project/Remove lists` and `Project/Merge lists`.
* Criteriated export of messages in CSV format: click on the green `Excel` icon under the menu bar.

Other actions

* Get information about a conversation or speaker: in the `List structure` tab, double-click on a conversation or speaker.
* Get Message table, speaker table or conversation tables: in the `List structure` tab, click on one of the buttons on the right to display the table of messages, speakers or conversations in the list. These tables are sortable, filterable, and can be updated in real time. The columns are filled completely and colored after analyzing the list. For the speakers, red means prominance. For discussions, purple means collective subjects. These are the same colors that were found on the statistics dashboard.
* Get the graph of the relationship between speakers according to discussions (This function is under development): do `List/Mapping`. The resulting graph is drawn using the Fruchterman-Reingold 'Force-directed ' algorithm. You can choose to display labels of vertices and arcs frequencies by checking the suitable boxes. Finally, the Girvan-Newman 'Edge-betweenness' clustering algorithm allows more detailed analysis of the structure of the graph but does not fully satisfy me, especially because of his disability (slowly) working on large graphs.
