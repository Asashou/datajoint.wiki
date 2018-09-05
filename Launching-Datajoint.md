#              Launching datajoint in python
1.
`djd --dbname=dj_mydbname`          #for launching the project using installed 'djd' bash script followed by any djd-specific kwargs
    2.
`run -im djd.main`                  #for opening in an already running Ipython session  
3.
`run -im djd.main -- --dbname=dj_d` #To connect to a particular database (e.g. dj_d, dj_pilot, dj_mydbname, ...)
4.
`run -im djd.main -- --user=write` #To connect with a particular username (read, write, execute)
5.
`run -im djd.main -- --password=mypass` #To connect with a particular password
6.
`run -im djd.main -- --host=myhostname` #To connect to a particular server
7.
`run -im djd.main -- --port=myhostport` #To connect to a particular server port

*.
`run -im djd.main -- --help` #For help with arguments:
`lsdb()` #To list all databases on the server 

   ### Schema ###
To view data in a schema without necessarily having access to the code that generated
all the tables, you can use `schema = dj.create_virtual_module(py_module_name, database)`