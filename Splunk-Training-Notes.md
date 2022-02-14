Module 1 - Introduction
-----------------------

What is Splunk?

-   Aggregate, analyze, and get answers from machines
    -   Indexes any data from any source
    -   Machine data flows from the devices we interact with
    -   90% of data accumulated by organizations is machine data
        -   Some is structured, some is not
        -   Unpredictable and difficult to process\
            Useful for:
    -   Application management
    -   Operations management
    -   Security & Compliance

Module 2 - Splunk Main Functions
-----------------------------------------------------------------------------------------------------------------------------------------

Splunk has five main functions we will investigate:\
Indexing\
Searching & Investigating\
Adding Knowledge\
Monitoring & Alerting\
Reporting & Analyzing\
*Indexing*\
The heart of Splunk, collecting from any datasource.

-   Think of Splunk like a factory
    -   Data is the raw materials and inspectors work to label the data with a source type
    -   Workers use the labels to give names to an event with timestamps
    -   Events are stored in the index and they can be searched and analyzed\
        *Searching & Investigating*\
        Using the Splunk searchbar, you can find events containing values
-   Can search across multiple datasources
-   Analyze and run statistics\
    *Adding Knowledge*
    -   These affect how data is interpreted and will help with reports, normalizing, and enriching data\
        *Monitor & Alert*
-   Identify issues, problems, and attacks before impacts
-   Create alerts for specific conditions and automate a response\
    *Report & Analyze*
-   Create dashboards to analyze data how you want
-   Kibana in the ELK Stack is exactly like this!

    In Splunk, there are 3 main processing components:
    -   Indexer
        -   Processes incoming machine data & search requests
        -   Store results as events
        -   Creates a number of files in sets of directories by age
            -   Efficient searching
    -   Search Head
        -   Search indexed data (sends search strings)
        -   Handle search requests and distribute the search requests to indexers
        -   Consolidate and enrich results from indexers
        -   Dashboards, reports, and visualizations
    -   Forwarder
        -   Instances that consume data and forward to indexers for processing
        -   Little resources and performance
            -   Reside on machines where data is sourced from
        -   Primary data supplier to indexer
    -   Deploying and Scaling
        -   Single instance to full infrastructure distribution
            -   Single instance
                -   Handles all functions:
                    -   Input
                    -   Parsing
                    -   Indexing
                    -   Searching
                -   Perfect for:
                    -   Proof of concept
                    -   Personal use
                    -   Learning
                    -   Small department sized environments
            -   As it scales, it is split across instances to increase capacity and indexing
                -   Clustering of search heads and indexers for making sure it is always available

Module 3
-----------------------------------------------------------------------------------------

Installing Splunk on various operating systems

-   Linux
    -   Grab software from Splunk.com with an account
    -   From Splunk Platform Products -> Splunk Enterprise -> Click the Linux tab -> Select package format for whichever distribution you are running
    -   Useful tools -> wget link if needed for CLI (obviously don't install as root) and can live in any directory
        -   /Opt install -> tar xvzf splunk.tgz -C /opt
        -   Navigate to the Splunk /bin -> cd /opt/splunk/bin
    -   Most common Splunk commands
        -   ./splunk start - Run Splunk
            -   ./splunk start --accept-license to accept the displayed license
                -   Asks you to create an admin for that instance and it will grab ports and generate keys
                    -   Displays address to navigate to
                        -   ./splunk stop
                        -   ./splunk restart
                        -   ./splunk help
-   Windows
    -   Option for GUI installer or CLI installer
        -   Will be using GUI
    -   Grab from Splunk.com from Platform Products and grab Enterprise
        -   Option for 32 or 64-bit
    - The wget option does exist for CLI as well
    -   Start the installer and accept license agreement (can be viewed as well)
        -   Can customize or install defaults
        -   Can change installation location
        -   Can choose account type
            -   Local - can access all data on or forwarded to the local host
            -   Domain - Collect from local and remote machines
        -   Create account & create shortcut options
        -   Splunk should open in default browser
-   Mac OS X
    -   Go to Splunk.com and grab from Platform Products
        -   Dmg is a disk image file & easy
        -   Tgz is an archive of the directory to install wherever you want for production
        -   Wget is also an option
    -   Click on the dmg and open the install window
    -   Go through installer
    -   Create a user in the dialogue pop up
    -   Confirmation appears if successful
    -   Terminal window is open when starting and will be asked to accept web connections, a helper link also appears (and can be started or stopped in the CLI)
        -   Same common commands as Linux
    -   Splunk opens in the web browser if successful
-   Splunk Cloud
    -   Subscription service and addresses need of capacity
    -   Cloud trial is only 15 days and will not last as long as the course
    -   Creates an instance once trial is activated and authentication begins when you go to access the server, once complete Splunk will open
-   Splunk Apps and Roles
    -   After logging in, you are directed to an app
        -   Pre-configured environments that sit on top of the Splunk instance to extend the prebuilt knowledge and capabilities
            -   A workspace to solve specific use cases
        -   Defined by those with Admin roles
-   3 Main roles
    -   Admin
        -   Most powerful, can install apps, ingest data, and create knowledge objects
    -   Power
        -   Create and share knowledge objects for user or an app and do real time searches
    -   User
        -   Only see their own knowledge objects and ones shared with them
    -   2 apps
        -   Home app
            -   Gives you a place to explore
                -   Launch and manage apps, find documentation, and create dashboards
                -   Admins can add and manage apps here
        -   Search and reporting app
            -   Most work is done here in power user role
        -   Many more apps exist and can be built

Module 4
-----------------------------------------------------------------------------------------

Types of Input

-   Data needs to get into the index before it can be searched

    -   Data is added by the admin user for the deployment How is data ingested?
-   Many different ways and options

-   Click Add Data icon to get to Add Data menu or through the Settings drop down in the Splunk bar

    -   Top of the page has onboarding guides for getting data
-   3 ways to ingest data at bottom of page

    -   Upload - Upload local files that only get indexed once (good for data that won't be updated)
    -   Monitor - Monitor files & directories, HTTP Events, network ports, or from data gathering scripts
        -   Windows-specific data options on Windows machines
            -   Event Logs
            -   File System Changes
            -   Active Directory
            -   Network Information
        -   Forward - Receive data from external forwarders
            -   Most production environments use them as their main source of data input Upload the Data Input
-   Click on the upload data and select a file or drag and drop for indexer

-   Splunk uses source types to categorize what is being indexed

    -   Indexing process frequently references the source type and is frequently used in searching
-   If Splunk recognizes the source type, it will use a pre-assigned label

    -   If it did not correctly define it, we can from the drop down menu and select source type or create a new one
-   Adjustments can be made to how Splunk processes timestamps and event breaks using the drop down menus

-   Splunk can with predefined source types know where to break the event, where the timestamp is located, and how to create field value pairs

-   When a predefined source type is not used

    -   Select default settings from drop down
    -   Splunk does not know how to break the events
    -   Customize source type
        -   Name
        -   Description
        -   Category
        -   Application to save to
        -   Selection made tells Splunk what app to apply the source to
        -   Select hostname Indexes
-   Directories where the data will be stored

-   Main Index

    -   Do not store all data in the main index
    -   Separate indexes can make searches more effective
        -   Limits amount of data being searched
        -   Only returns data from that index
        -   Limit access by user role
    -   Most deployments need you to retain data for different time intervals
    -   Files indexed using the upload input option get indexed once
-   Monitor Input

    -   Monitor option is similar to the upload option
    -   Taken to a page where we can select what sources to monitor
        -   Files and directories
        -   HTTP Events
        -   TCP/UDP Ports
        -   Custom scripts
    -   Continuously monitor for live updates
    -   Can whitelist or blacklist files in a directory
    -   Define hostname and select index
    -   Select app context in Input settings page
-   Forwarders

    -   In most production environments, forwarders will be used as the source of data input
    -   <https://docs.splunk.com/Documentation/Splunk/latest/Data/Usingforwardingagents>
    -   <https://docs.splunk.com/Documentation/Splunk/latest/AdvancedDev/ModAlertsIntro>

Module 5
-----------------------------------------------------------------------------------------

Search and Reporting App

-   Provides default interface for searching and reporting data
-   Create knowledge objects, reports, dashboards, etc.
-   7 main components
    -   Splunk bar allows you to edit accounts, view system-level messages, edit and manage configurations, monitor progress of search jobs, and help
    -   App bar allows you to navigate the application
    -   Search bar to run searches
    -   Time range picker allows you to pick events from specific time periods
    -   How to search panel with documentation on searching
    -   What to search panel gives a summary of data what is indexed
        -   Data summary of host, sources, and sourcetypes
    -   Search history lets you search and rerun past searches Using the Search Bar
-   Enter information to search for
-   Using search bar to see if somebody is logging into the server using bad credentials -> Type failed
    -   Splunk displays matching terms, contextual matches, and syntax documentation
-   See fails over the last 7 days in the time picker
    -   Limit by time for faster results and best practice
-   Once time range is selected, the search is sent to Splunk and becomes a search job
-   New search page opens and contains a Save As menu, search result tabs, search action buttons, search mode selector, and timeline
-   Events containing text searched for shows up in the event list
    -   Fields that were extracted are in fields sidebar
-   Save As menu saves as to knowledge objects
-   By default, presented with Events tab
-   Patterns tab lets you see patterns in data
-   Stats or visuals will be presented if available
    -   Instant pivot, quick reports, and search commands documentation are also available
    -   Commands that create stats or visualizations are called transforming commands
    -   Transform event data into data tables
-   See total events searched and return a random sample
-   Search actions let us edit searches by sending to background, inspect, or delete search jobs
    -   Icons can pause, stop, share, or print,
        -   Share via link
-   By default, search jobs active for 10 minutes after its run, after it will need to be run again to return results
-   Shared search jobs are active for 7 days and everyone will see results from when it was first ran
-   Export events to raw, csv, xml, or json
-   3 search modes
    -   Fast
        -   Cuts down on info returned
        -   Field discovery disabled
        -   Return required and default info
    -   Smart
        -   Toggle behaviors based on type of search running
    -   Verbose
        -   As much data as possible, including fields being discovered
-   Timeline is a visualization of events segmented over time
    -   Dynamically decided by time selected or time range
-   Can use zoom links to specify time
-   Selecting or zooming into events uses your original search job
    -   When zooming out, it needs to run a new search for a job to see time selected Events and Fields
-   Use returned events to expand searches and interact with data
-   Text searched is highlighted
-   Returned in reverse chronological order
-   Timezone is normalized in an index, but timestamp in events for timezone for user account
-   Default fields of a host, source, and sourcetype
-   Clicking on text in events will allow you to add text to the search, exclude, or launch new search for it
    -   Can open redefines search in new browser window
-   Selecting the info button next to the event shows all extracted fields for the events
-   Dropdown for event actions and link for field actions
-   <https://docs.splunk.com/Documentation/Splunk/latest/Knowledge/CreateworkflowactionsinSplunkWeb>
-   By default, the events shown in a list view
    -   Options to display as table or raw events

Search Everything

-   Using wildcards to cast a wider net with searches
-   Adding an asterisk to search text returns any event that starts with the word
    -   Includes other words with that word in it as well
    -   Can be used with field searches
-   Uppercase booleans of AND, OR, and NOT can also be used with multiple terms
    -   Ex. failed NOT password and failed OR password
-   Boolean operations have an order of evaluation
    -   NOT clauses first, then OR, and lastly AND
    -   Parentheses are used to control the order, like PEMDAS
        -   failed NOT (success OR accepted) would search success or accepted first
-   Exact phrases are searched in quotes
-   Searches terms with quotes - backslash to escape them ex. Info "user \"chrisV4\" not in database"

Module 6
-----------------------------------------------------------------------------------------

Using Fields

-   Fields info
    -   Fields sidebar shows all information extracted at search time
        -   Selected fields
            -   Utmost importance
            -   Bottom of events and top of fields list
            -   Default of host, source, and sourcetype
        -   Interesting fields lists
            -   Fields that have values in at least 20% of the events
            -   A next to a value denotes a string value
            -   Hash denotes a numeral
        -   Clicking on a field shows a list of values for the field, count of values, and percentage of events the value shows up in
        -   Launch quick reports based on the field and add to the selected fields list
        -   Available quick reports will be different depending on values
            -   Is a transformed search and display results as statistical data
        -   When adding a field to the selected field, it will show in the events where it occurs and persist for later searches
        -   See all fields by using All fields link at top of list or more fields link at the bottom
        -   Filter fields, see number of values, coverage, type, and add a field
-   Searching fields
    -   Run and refine searches by using fields
        -   Sourcetype=linux_secure for example
    -   Field searches are case sensitive, values are not
    -   Operators of = or != to can be used with numeric or string values
    -   Operators of > < or >= =< can be used with numerical values
    -   Fields can be added to the search by clicking on the value in the fields list
    -   Booleans can also be used
    -   Operators and booleans can cause drastic differences in results due to how they are interpreted
    -   IN operator stops you from chaining different operators
        -   Following a field name with values wanted to be included wrapped in parenthesis

Module 7
-----------------------------------------------------------------------------------------

Best Practices

-   In search
    -   Time to limit the events is the most efficient way to search
        -   Less data means faster
    -   Default fields of index along with time are the most powerful
    -   The more you tell the search engine, the better results you will get
    -   Inclusion is better than exclusion
    -   Apply filtering commands as early as possible in searches to limit number of events
-   Using time
    -   Several preset times shipped by default
        -   Relative and date and time ranges
        -   Run real time searches as well
    -   Realtime let you monitor what is happening in a realtime stream of information
        -   Time selected limits to only the events occuring between the earliest and latest times selected
    -   Event list will remove events older than the time selected and update in realtime as they happen
    -   Customizing the time range can be done in the advanced tab
    -   Time abbreviations are used to tell Splunk the time range
        -   -   for time ago
        -   S for seconds
        -   M for minutes
        -   H for hours
        -   D for days
        -   W for weeks
        -   Mon for month
        -   Y for years
    -   @ can be used to round down to the nearest unit
    -   Specify time ranges in the search bar using earliest= and latest=
-   Indexes
    -   Filter events early in the search
    -   Use multiple indexes to segregate data
        -   Make searches more efficient
        -   Limit access for security reasons
    -   Indexes are searched using index=
        -   Can search multiple indexes
    -   Wildcards can be used in index values

)Module 8
-----------------------------------------------------------------------------------------

SPL Fundamentals

-   Search Syntax
    -   Search language built from 5 components
        -   Search terms
        -   Commands
            -   Tell splunk what to do with the results
            -   Creating charts, computing stats, formatting
        -   Functions
            -   Explain how to compute and evaluate the results
        -   Arguments
            -   Variables to apply to function
        -   Clauses
            -   Explain how results are grouped or defined
-   Visual pipeline
    -   As you type, search assistant tries to help and search components are colored
        -   Booleans in orange
        -   Commands in blue
        -   Command arguments in green
        -   Functions in purple
    -   When you place cursor behind a parenthesis, matching parenthesis will highlight to see what is happening between them
    -   Hot keys
        -   Ctrl key \ (Cmd \ for Mac) will cause the pipe to move to the next line
            -   Easier to read
    -   Preferences + SPL Editor to edit line numbers, search assistant, and auto format
        -   Themes can also be chosen
            -   DARK MODE
-   Limits Explained
    -   Left to right flow piped into commands
    -   Splunk reads the results from disk and makes a copy in memory
        -   Removing events not in search results
    -   When an item is removed, it is no longer available for later search commands
-   Fields Command
    -   Allow you to include or exclude specific fields
        -   Limit fields displayed for faster search
    -   Fields is the search command
        -   fields status clientip - Includes fields in search
        -   fields - status clientip - Removes fields from search
    -   Internal Splunk fields will always be extracted
        -   _raw and _time
        -   Can remove from displayed results using the fields minus command
    -   Field extraction is the most costly part of search
    -   Field inclusion happens after field extraction and can improve performance
    -   Field exclusion happens after field extraction and only affects displayed results
-   Table Command
    -   Similar to field command
        -   Specified commands are kept in results
        -   Table command retains data in tabulated format
    -   Entering table command gets an easy to read table
        -   Column headers are field names
        -   Rows are values
        -   Each row represents an event
        -   Columns in order given in the arguments
        -   Rearrange columns by changing order of arguments
-   Rename Command
    -   Rename fields
    -   rename (field) as "New Name"
    -   Fields command allows you remove the old field
        -   fields - (FIELD)
        -   Wrap the name in quotes if it is a phrase
-   Dedup Command
    -   Remove duplicate events
    -   Dedup (duplicate field)
-   Sort Command
    -   Sort by ascending or descending order
    -   sort (field)
        -   String data sorted alphanumerically
        -   Numeric data sorted numerically
    -   By default assorted by ascending
        -   Indicated by sort + (field) too
        -   Sort by descending order with a - sign
    -   Spaces between operator affect all field
        -   -(field) will only affect that field next to it
    -   Limit argument
        -   (field)=N

Module 9
-----------------------------------------------------------------------------------------

Transforming Commands

-   Order the search results into a data tab for statistical purposes
-   Help transform search results into visualizations
-   Top command
    -   Finds the most common values in a given field
    -   Pipe searches into top
    -   Automatically returns percentages and count
    -   Limits to the top 10 by default
        -   Limit clause is added for more, limit of 0 gets all results
    -   Top command clauses
        -   Limit = init
        -   Countfield = string
        -   Percentfield = string
        -   Showcount = True/False
        -   Showperc = true/false
        -   Showother = true/false
        -   Otherstr = string
    -   By clause
        -   Split by another field
    -   Rare Command
        -   Same as top command but shows the least common values
        -   Same syntax
    -   Stats command
        -   Produce stats of the search results
        -   Common functions
            -   Count
                -   Number of events returned
            -   Distinct Count
                -   Count of unique values for a field
            -   Sum
                -   Sum of numeric values
            -   Average
            -   Min
            -   Max
            -   List
            -   Values
                -   List unique values of a field
        -   Count function
            -   stats count
            -   Stats count AS "Name" to be more specific
            -   Can use by clause
        -   Distinct Count
            -   stat distinctcount(field argument)
            -   Can use as and by clauses
        -   Sum command
            -   Produce a sum of field values
            -   stats sum(field)
            -   Can use as and by clause
        -   Average/Min/Max
            -   Only work on numeric values
            -   stats(avg/min/max) as and by can be used
        -   List command
            -   Organized list
            -   Stats list(field)
        -   Value function
            -   Works like list function
            -   stats values(field)

Module 10
-------------------------------------------------------------------------------------------

Reports and Dashboards

-   Reports
    -   Save as > Report
    -   Display a time range
    -   Results are returned and you can show time ranges if you want
    -   All reports in the report app
    -   Edit menu to edit the report, copy, or delete
    -   Reports can be run in time intervals
    -   Report acceleration means reports are stored in a smaller summary of data and only the results are searched
    -   Reports can be created from the fields sidebar
-   Visualizations
    -   View statistical values as a chart
    -   Displays stats about segments by hovering over chart components
    -   Many different charts
-   Dashboards
    -   Start creating with a search
    -   Visualize it
    -   Save As > Dashboard panel
    -   Time range picker only works on panels with an inline search
        -   Clone to inline

Module 11
-------------------------------------------------------------------------------------------

Pivots and Datasets

-   Pivot
    -   Users can design reports without needing to make a search string
    -   Data Models
        -   Knowledge objects that provide data structures that drive pivot
        -   Created by Power and Admin users
    -   Datasets
        -   Smaller sets of data for a specific purpose
    -   Settings > Data model > Pivot
    -   Can be saved as report panels
-   Instant Pivot
    -   For less experienced users with no existing data models
    -   Entering a non transforming command with pivot as a visualization option
    -   Basically makes a data model
-   Datasets
    -   Allowing users access to small bits of data for operational intelligence
    -   Select datasets from search bar
    -   Find data and get answers faster

Module 12
-------------------------------------------------------------------------------------------

Lookups

-   Intro
    -   Allow you to add fields and values not included in the indexed data
    -   Combine fields from sources external to the index
    -   A look up is categorized as a dataset
    -   Two steps to set up a lookup file
        -   Define a lookup table
        -   Define the lookup
    -   Lookup can run automatically
    -   Case sensitive by default
    -   inputlookup is the command to display data from a lookup file
    -   Field names are the first row in a .csv file the field represents
-   Lookup Table
    -   Settings > Lookups > Add new
    -   Select destination app for the lookup and only be available for that app
    -   Change permissions of the lookup table file
-   Define the Lookup
    -   Settings > Lookups > Add New
    -   Time-based, file-based, name it, etc.
    -   Advanced options can make it non-case sensitive
-   Lookup Command
    -   Pipe into lookup and the lookup file
    -   OUTPUT will return specific things
    -   OUTPUTNEW prevents overwriting things with the same name
-   Automatic Lookups
    -   Want it to be automatically done in searches
    -   Settings > Lookups > Add New > Fill into info > Map to fields that the values will go to
-   Additional Options
    -   Populate a lookup table with search results
    -   Define lookup based on external script or command
    -   Use DB connect app
    -   Use geospatial lookups to create queries that can be used to generate choropleth map visualizations
    -   Populate events with KV Store fields

Module 13
-------------------------------------------------------------------------------------------

Scheduled Reports and Alerts

-   Scheduled Reports Intro
    -   Report running on a scheduled interval
-   Create a Scheduled Report
    -   Save as > Report > Give a name > No time range picker > Schedule in additional settings > Select frequency
    -   Running concurrent reports and searches behind them can put a big demand n system hardware even if everything is configured to the hardware
        -   Schedule priority setting to manage reports without straining hardware
        -   Only for admin users
        -   Only include a schedule window if the report doesnt need to start at a specific time
        -   Add actions like sending as an email
-   Managed Scheduled Reports
    -   Settings > Searches, reports, alerts > Click name of report
    -   Edit reports
    -   Embedding reports makes it accessible to anybody on the web page to see the report
    -   Will not show data until search is done
-   Alerts
    -   Based on searches that run on a scheduled interval or in real-time
    -   Results meet a predefined match
    -   Can:
        -   List in interface
        -   Log events
        -   Output to a lookup
        -   Send to a telemetry endpoint
        -   Trigger scripts
        -   Send emails
        -   Use a webhook
        -   Run a custom alert
    -   Can be shared to all apps
    -   Triggered by a saved search
    -   Create an Alert
        -   Define a search
        -   Save as > Alert > Title > Alert permissions
        -   Scheduled or real-time
            -   Set a schedule and time range for the search to run
            -   Action is triggered when criteria matches
        -   Real-time alerts run continuously and can place more overhead on a system performance
    -   Manage Alerts
        -   Triggered Alerts in the activity bar