Welcome to the agriculture_monitoring wiki!


L'application est accessible via [http://latep.appolo.fr:3000](http://latep.appolo.fr:3000)

PS: le bug de connexion provient du droit en local -> il faut faire un `chmod 600` sur la clé

Tout se lance tout seul !

# Mise à jour code:

```
cd ~/code/agriculture_monitoring/
git pull
```



# MONGO

* pour connaître l'état: `sudo systemctl status mongod`
* pour arrêter (manuellement) : `sudo systemctl stop mongod.service`
* pour démarrer (manuellement): `sudo systemctl start mongod.service`
* pour lancer au démarrage : `sudo systemctl enable mongod.service`
* pour ne plus lancer au démarrage : `sudo systemctl disable mongod.service`

Pour lancer le shell Mongo : `mongo`


