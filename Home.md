# Polygon Database

## What is Polygon DB?
Polygon DB was designed to be similar in MongoDB. However, unlike MongoDB, it can allow for more flexibility and can be used on very small servers. In addition, Polygon has the ability to easily create databases each with their own password. In addition, PolygonDB takes advantage of concurrency and Ownership + Borrowing in order to maximize efficiency. 

## Installing PolygonDB
### Local (On Your PC / Device) - *Recommended for Developers*
1. Install Tools Needed:
* [https://go.dev/](https://go.dev/) - **Needed**
* [https://git-scm.com/downloads](https://git-scm.com/downloads) - **Not Necessarily but It's Easier**


2. Clone / Download the Code
Download the Zip (or ``git clone``) the code. 
If you are downloading via zip, extract the files onto a folder. 

3. Build it
Use the command ``go build``, this would compile the code into a .exe (or file appropriate to your CPU architecture / OS)

4. Adjust Settings.json and Database Folder. And you are ready to go.
### Onto Pterodactyl Server - *Easier*
1. Install / Copy the Json Pterodactyl Egg 
* [https://github.com/JewishLewish/PolygonDB/tree/main/pteroeggs](https://github.com/JewishLewish/PolygonDB/tree/main/pteroeggs)