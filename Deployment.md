Let's run on Ubuntu 16

After you install docker on Ubuntu 16

sudo docker pull elasticsearch

elasticsearch docker requires lots of memory.  A workaround can be found at their [github](https://github.com/docker-library/elasticsearch/issues/98)
sudo docker run -e ES_JAVA_OPTS="-Xms1g -Xmx1g" elasticsearch:5.0.0-alpha2 -d

sudo apt-get install python

sudo apt install python-pip
pip install csv2es

csv2es --delete-index --index-name addresses --host http://0.0.0.0:9200/ --doc-type address --import-file data/unix.txt --tab

sudo apt install npm

npm install

then Magic!

And it appears!
also to make it run permanently I installed forever
http://stackoverflow.com/questions/12701259/how-to-make-a-node-js-application-run-permanently
npm install forevever
forever server.js