Using Ruby 2.1 and Rails 2.3
```
export PKG_PATH=http://ftp2.fr.openbsd.org/pub/OpenBSD/5.7/packages/$(machine)
pkg_add git   
cd /var && git clone https://github.com/wesley974/mailserv.git
sh ./mailserv/install/install.sh
rake -s -f /var/mailserv/admin/Rakefile  mailserv:add_admin
```