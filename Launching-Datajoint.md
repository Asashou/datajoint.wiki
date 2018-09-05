#              Launching datajoint in python
1.<br/>
`djd --dbname=dj_mydbname`          #for launching the project using installed 'djd' bash script followed by any djd-specific kwargs<br/>
2.<br/>
`run -im djd.main`                  #for opening in an already running Ipython session  <br/>
3.<br/>
`run -im djd.main -- --dbname=dj_d` #To connect to a particular database (e.g. dj_d, dj_pilot, dj_mydbname, ...)<br/>
4.<br/>
`run -im djd.main -- --user=write` #To connect with a particular username (read, write, execute)<br/>
5.<br/>
`run -im djd.main -- --password=mypass` #To connect with a particular password<br/>
6.<br/>
`run -im djd.main -- --host=myhostname` #To connect to a particular server<br/>
7.<br/>
`run -im djd.main -- --port=myhostport` #To connect to a particular server port<br/>

*.<br/>
`run -im djd.main -- --help` #For help with arguments:<br/>
`lsdb()` #To list all databases on the server <br/>

   ### Schema ###
To view data in a schema without necessarily having access to the code that generated
all the tables, you can use `schema = dj.create_virtual_module(py_module_name, database)`