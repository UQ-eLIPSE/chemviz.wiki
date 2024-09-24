## Create the zone
```
triton instance create --name=chemvis-001 --network=zones webproject z1-standard
ssh chemvis-001
```
## Install Node 10 and create SSH key for github
```
npm i -g n
n 10
ssh-keygen
```
Copy the ssh public key and add it to `Deploy Keys` on Github (https://github.com/UQ-eLIPSE/chemviz/settings/keys).

## Clone, build and setup Nginx to read the build distribution.
```
git clone git@github.com:UQ-eLIPSE/chemviz.git
cd chemviz
git checkout master
yarn
cp -R build /var/www/htdocs
vim /etc/nginx/sites-enabled/https-site
   root         /var/www/htdocs/build;
   location /ping {
                        access_log off;
                        return 200 'pong';
                }

nginx -t 
systemctl restart nginx
```
