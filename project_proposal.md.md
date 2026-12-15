# **Computer Studies 2** 

**Grade:** Grade 8 **Section:** Camia **Group:** 1 **Date:** December 15, 2026 

**Members:** 

- Roy Jose T. Manangan 

- Trams P. Mamaradlo 

- Ralfy Keifer T. Cerezo 

## **Project Title** 

**Student requirements checking system, date calendar and tick-list** 

## **Project Overview** 

The Student requirements checking system assists students to monitor what they need to complete for school. It also enables students to identify upcoming dates on which they have work to submit. Finally, it allows students to identify whether requirements have been (tick) or have not yet been (cross) completed. Students can provide information relating to each requirement including subject area, name and due date. Notifications of upcoming due dates are also provided along with calendar displays and tick-lists. 

## **Problem to be Solved** 

Students often need to manage numerous requirements (for example homework, laboratory work, essays and project work) across various school subjects. They must then determine both what is due next and which requirements have already been completed. Managing information in this way can cause students to fail to recognise when work is due and/or forget which requirements still need to be completed. The Student requirements checking system addresses this by providing students with an integrated solution comprising a date calendar, requirements due date identifier and tick-list. 

## **Objectives** 

By the end of this project the system should be able to: 

1. Store and retrieve student information regarding school requirements and whether they have been completed. 

2. Add, display, amend and delete student requirements. 

3. Provide a date calendar together with a facility to identify which requirements are due on particular dates (or within a specified period of time). 

4. Enable students to view and modify (between completed – true, and not yet completed – false) requirements on a tick-list. 

5. Search for and/or sort student requirements according to subject, due date and/or completion status so that progress reports can then be produced. 

## **Application Features** 

|Feature|Functionality|Result|
|---|---|---|
|**Create Record**|Request information (subject,<br>title, due date, and initial<br>completion status) from user<br>regarding each school<br>requirement. Validate entered<br>information then store details.|Message confirming successful<br>creation. Updated list of<br>requirements.|
|**Display Requirements**|Display a list (with reference<br>numbers) of all stored<br>requirements together with<br>indication of whether each has<br>beencompleted or not.|Table with columns for number<br>(#), status (tick or cross),<br>subject, and title. Information<br>provided includes the number<br>of requirements.|
|**Tick List**|Enable students to see which<br>requirements have and have<br>not been completed. Allow<br>students to alter the status<br>(completed/not completed) of<br>anyrequirement.|Updated number of completed<br>requirements.|
|**Date Calendar and Due Date**<br>**Identifier**|Display a calendar (for a<br>specified month and year).<br>Indicate (and/or list)<br>requirements due on a<br>specified date (or during a<br>specified period) to help<br>students recognise when work<br>is due.|Calendar with highlighted dates<br>indicating requirements due.<br>List of requirements due (soon<br>and/or past due dates).|
|**Amend Record**|Select a specific requirement<br>(using its reference number) to<br>change details (subject, title,<br>due date and/or completion<br>status).|Updated requirement details<br>(both in system and in JSON<br>file).|
|**Delete Record**|Delete a specified requirement<br>(again identified using its<br>reference number) if it is no<br>longer required.|Message advising that a<br>requirement has been deleted.<br>Updated list of requirements.|
|**Search, Filter and Sort**|Search for requirements (based<br>on keywords) and/or select<br>those meeting specified criteria<br>(for example subject, due date<br>and/or completion status).<br>Further allow sorting of<br>requirements by date and/or<br>subject.|<br> <br>Updated list of relevant<br>requirements.|
|**Produce Report**|Provide summary information<br>relating to student requirements<br>including – overall number of<br>requirements; number of<br>completed and not yet<br>completed requirements;<br>requirements grouped by|<br>Structured text-based report<br>containing summary information<br>on student progress and<br>information on approaching due<br>dates for requirements.|



|Feature|Functionality|Result|
|---|---|---|
||subject; and details of imminent<br>due dates.||
|**Store and Retrieve Data**|On starting up, read in<br>previously stored student<br>requirements (from<br>data/requirements.json).<br>Automatically save any<br>amended information (either<br>requirements or tick-listdetails).|Maintain<br>data/requirements.json file<br>between system uses.|



## **Data** 

|Field|Type|Description|Example|
|---|---|---|---|
|subject|string|Name ofschoolsubject|ComputerScience2|
|title|string|Concise name for a<br>school requirement|Project Milestone 1<br>Proposal|
|due_date|string (in ISO date<br>format – YYYY-MM-<br>DD)|Date by which a<br>requirement must be<br>submitted|2026-12-20|
|completed|boolean|Indicates whether or<br>not a requirement has<br>been completed (true =<br>completed; false = not<br>yetcompleted)|<br>false|



● **Data Source:** User-entered school requirement details. 

