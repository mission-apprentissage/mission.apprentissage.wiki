# GET SSL
https://gist.github.com/sbenfares/68c7cf348dcb114d06f890d780558388

# Import a collection
```
scp -rC etablissements.json antoine@51.103.44.247:etablissements.json
sudo cp etablissements.json /opt/tables-correspondances/data/mongodb/backups/etablissements.json
sudo bash tools/backup-mongodb.sh 
sudo docker exec tables_correspondances_mongodb bash -c "mongoimport  --uri mongodb://localhost:27017/tables-correspondances --file=/data/backups/etablissements.json --collection=etablissements --jsonArray"
```

# Restore 
cp -R backup /opt/tables_correspondances/data/mongodb/backups/20200107-Backup
sudo docker exec tables_correspondances_mongodb bash -c "mongorestore --gzip --drop --uri mongodb://localhost:27017/tables_correspondances /data/backups/opco-20201229/codeencodesidccs.bson.gz --collection=codeencodesidccs --db=tables-correspondances"


# No space left
`"ENOSPC: no space left on device, .... ` 

```
docker system prune --force --volumes
```

# Setup-vm impossible

Raison : 
- Le serveur bloque lors d'un `do-release-upgrade`
- Le script setup-vm n'aboutie pas

```
fatal: [51.38.49.216]: FAILED! => {"changed": false, "msg": "Failed to update apt cache: W:Updating from such a repository can't be done securely, and is therefore disabled by default., W:See apt-secure(8) manpage for repository creation and user configuration details., E:The repository 'http://security.ubuntu.com/ubuntu impish-security Release' no longer has a Release file., W:Updating from such a repository can't be done securely, and is therefore disabled by default., W:See apt-secure(8) manpage for repository creation and user configuration details., E:The repository 'http://nova.clouds.archive.ubuntu.com/ubuntu impish Release' no longer has a Release file., W:Updating from such a repository can't be done securely, and is therefore disabled by default., W:See apt-secure(8) manpage for repository creation and user configuration details., E:The repository 'http://nova.clouds.archive.ubuntu.com/ubuntu impish-updates Release' no longer has a Release file., W:Updating from such a repository can't be done securely, and is therefore disabled by default., W:See apt-secure(8) manpage for repository creation and user configuration details., E:The repository 'http://nova.clouds.archive.ubuntu.com/ubuntu impish-backports Release' no longer has a Release file."}
```

La version ubuntu n'est plus supporté (rencontré sur les release 20.04 & 21.1 sur OVH). 
Il faut donc mettre à jour le serveur pour faire aboutir le setup-vm. 

Une des solutions possible est la suivante - une fois connecter au serveur:  
- Commenter tous les répertoires utilisé par la version de ubuntu pour fetcher les packages du fichier source.list
- Faire un `upgrade dist` puis un `upgrade` -> le serveur va certainement vous demandez de redémarrer, faite-le.
- le serveur accepte alors un `do-release-upgrade`
