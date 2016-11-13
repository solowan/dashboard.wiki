Installation (Server)
Follow the next steps in the machine where you want to deploy SoloWAN Dashboard to view
statistics from optimizers:
Download code from git repository:
git clone https://github.com/centeropenmiddleware/solowan-dashboard.git
1.
Install required packages:
For Debian / Ubuntu:
apt-get install apache2
add-apt-repository ppa:openjdk-r/ppa
apt-get update
apt-get install openjdk-8-jdk
2.
Copy HTML code to Apache Server:
cp -dr solowan-dashboard/server/html/* /var/www/html/
3.
Configure Apache Server:
ln -sf /etc/apache2/mods-available/proxy.load /etc/apache2/mods-enabled/proxy.load
ln -sf /etc/apache2/mods-available/proxy_http.load /etc/apache2/mods-enabled
/proxy_http.load
echo "ProxyPass /o1_management http://o1:4001" >> /etc/apache2/apache2.conf
echo "ProxyPass /o2_management http://o2:4001" >> /etc/apache2/apache2.conf
4.
Add the next line in VirtualHost section of /etc/apache2/sites-enabled/000-default.conf to
enable CORS:
Header set Access-Control-Allow-Origin "*"
5.
Customize /etc/hosts of server with optimizers IP Addresses:
For example, if optimizers are located at 192.168.0.1 and at 192.168.1.1, it is necessary to
6.
centeropenmiddleware / solowan-dashboard
Code Issues 0 Pull requests 0
Pages 6
Home
Installation Optimizers
Installation Server
License
References
Views
https://github.com/centeropenmiddleware/so
Personal Open source Business Explore Pricing Blog Support This repository Search Sign in Sign up
7 2 2
 Projects 0 Wiki Pulse Graphs
 Watch Star Fork
Installation Server · centeropenmiddleware/solow... https://webcache.googleusercontent.com/search...
1 de 3 13/11/16 02:01
add this entries to /etc/hosts:
192.168.0.1 o1
192.168.1.1 o2
Otherwise, you have to modify server/proxy/conf/proxy.xml with the optimizers IP Addresses.
Customize /etc/hosts of client with server IP Address:
For example, if server is located at 192.168.100.1, it is necessary to add this entry to
/etc/hosts:
192.168.100.1 sta
Otherwise, you have to modify server/html/props/views.properties with the server IP Address.
7.
Run statistics server with SoloWAN Dashboard:
service apache2 restart
./solowan-dashboard/server/proxy/bin/install.sh
./solowan-dashboard/server/proxy/bin/statistics-proxy-service start
8.
Configuration file of Proxy Module (server/proxy/conf/proxy.xml)
You can edit this file to process the data gathered by the collectors and send it to the clients. The
format of the XML file is the following:
servers: Servers list.
server: Server ID.
port: Server port.
paths: List of paths.
path: It specifies the path in which the clients try to connect and the WebSocket
port of collectors.
formulas: List of formulas.
value.prev: the previous value of a variable.
value.time: the time in which a variable was generated.
value.mathFormula: formula that will be applied to a set of variables.
value.before: the value that a variable had some time ago.
value.constant: the previous constant value of a variable
value.rename: it renames a variable.
value.reset: it resets a variable.
There are two examples of this configuration file: proxy.xml-1_pair_of_optimizers (default) and
proxy.xml-3_pairs_of_optimizers.
Configuration file of HTML Module (server/html/props/views.properties)
You can edit this file to customize the dashboard that will be load in the client browser. The format
of the file is the following:
munin_history: View that shows the images that the Munin Server generates.
statistic_online: View that shows statistics in real time, as much the resources information as
network traffic.
management: View that allows you to execute commands remotely.
There are two examples of this configuration file: views.properties-1_pair_of_optimizers (default)
Installation Server · centeropenmiddleware/solow... https://webcache.googleusercontent.com/search...
2 de 3 13/11/16 02:01
and views.properties-3_pairs_of_optimizers