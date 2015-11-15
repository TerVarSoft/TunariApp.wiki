Elk will help us to present the statistics of our project:

-

###Download ELK:

- You can find last versions here: https://www.elastic.co/products

###Copy distrubutables:

- Copy all the folders and files you find into your elasticsearch to TunariApp/ELK/elasticsearch
- Copy all the folders and files you find into your logstash to TunariApp/ELK/logstash
- Copy all the folders and files you find into your kibana to TunariApp/ELK/kibana

###Start elasticsearch and kibana

- Go to TunariApp/ELK/elasticsearch/bin and run the command: elasticsearch
- Go to TunariApp/ELK/kibana/bin and run the command: kibana

###Start parsing logs with logstash:

- Open the file TunariApp/ELK/logstash/config/tunariApp.conf
- Create a new file: TunariApp/ELK/logstash/config/dev-file-elasticsearch.conf
- Copy the content of tunariApp.conf to dev-file-elasticsearch.conf
- Modify the path file to the path of your logs into dev-file-elasticsearch.conf
- Go to TunariApp/ELK/logstah/bin and run the command: logstash agent -f ./../config/{dev-file-elasticsearch,*filter*}.conf

###See the results:

- Navigate to localhost:5601
- Go to settings section, go to objects section and import the file TunariApp/ELK/kibana/dashboards/tunariAppDashboards.json
- Go to dashboards section, and open any dashboard.
- Modify products quantities and make sellings to see the statics in kibana