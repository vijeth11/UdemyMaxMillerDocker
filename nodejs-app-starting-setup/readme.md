### **Commands To Run**

**-it** :- open interactive terminal to see the console output of app running in container

**-p** :- expose 80 port of container to 3000 port of host system
<code>

    docker build .
    docker run -it -p 3000:80 <image id>

</code>