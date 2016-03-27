Add this configuration file : mongo.cfg:

systemLog:
    destination: file
    path: e:\Tervarsoft\Projects\TunariApp\server\data\mongod.log
storage:
    dbPath: e:\Tervarsoft\Projects\TunariApp\server\data


Run this command:

"C:\mongodb\bin\mongod.exe" --config "C:\mongodb\mongod.cfg" --install

Info:
https://docs.mongodb.org/master/tutorial/install-mongodb-on-windows/