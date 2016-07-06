![](http://i.imgur.com/aGZHJ0H.png)

The main purpose for nightmare report is to connect via OPC protocol (an industrial protocol for communication) to an
embedded system, to gather data during production (a batch lot) and to produce a report showing data and plots relevant to data acquired during the production time window.

Configuration files will include:
config.csv (to define tag and datatypes to be monitored via OPC)
settings.xml (all the configuration data)

The system is built around several Python 2.7 scripts:

program.py
read_settings.py
csvreader.py
ftptransfer.py
headergen.py
reportgen.py
csvgen.py

The system is completed by a PostgreSQL Server to store and retrieve data

The main type of data acquired during production is live data read by sensors from the PLC. Temperature, Pressure, Flows, Air Speed, Analyzers Data etc. These variables are floating points values acquired at a certain sampling frequency. Another variable is triggering the start and end of the batch. Nightmare report will record data inside the time window considered by the start and end of the batch and will push all the data acquired during this window onto the SQL server.

Other data is typically pulled off the embedded machine via FTP as CSV files containing other relevant data. Data is parsed and pushed into the SQL server again.

The last step is the creation of a PDF file containing all the data acquired and organized through a ReportLab template.

The report generation might be called independently specifying a batch id recorded at production time.

--------------------------------------------------------------------------------
Definition of [PLC](https://en.wikipedia.org/wiki/Programmable_logic_controller)

Definition of [OPC](https://en.wikipedia.org/wiki/Open_Platform_Communications)

