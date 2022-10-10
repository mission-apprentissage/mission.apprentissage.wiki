Suite à une montée de version de distribution ubuntu de 20.04 à 22.04 LTS fail2ban a cessé de fonctionner en raison de packages python manquants.

Le problème a été solutionné en réinstallant fail2ban 1.0.1 avec la procédure suivante : 

Pour avoir l'état du fail2ban a tout moment sur le host : service fail2ban status


1) download de fail2ban
```
wget https://github.com/fail2ban/fail2ban/releases/download/1.0.1/fail2ban_1.0.1-1.upstream1_all.deb \
     https://github.com/fail2ban/fail2ban/releases/download/1.0.1/fail2ban_1.0.1-1.upstream1_all.deb.asc
```

2) check signature (if you want to be sure file is unmodified):

```
gpg --verify fail2ban_1.0.1-1.upstream1_all.deb.asc fail2ban_1.0.1-1.upstream1_all.deb
```
3) view details of the package:
```
dpkg -I fail2ban_1.0.1-1.upstream1_all.deb
```

4) to ensure the upgrade run gentler (protocol of previous version may be incompatible), stop fail2ban before install:

- using service:
```sudo service fail2ban stop```
- using client:
```sudo fail2ban-client stop```

5) install package using dpkg (standalone package, don't regard dependencies):

```
sudo dpkg -i fail2ban_1.0.1-1.upstream1_all.deb
```

- if the package introduces some "broken" dependencies (I don't think so in case of fail2ban which has few dependencies), to fix the unmet dependency issue, run this:

```
sudo apt -f install
```

6) Restart the service :
- using service:
```sudo service fail2ban stop```
- using client:
```sudo fail2ban-client stop```
