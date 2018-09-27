Welcome to the general-lib wiki!

### NPM:
**Proxy**: 
 1. Linux :
 - *Add*:
    - npm -g config set proxy "http://<server>:<port>/"
    - npm -g config set https-proxy "https://<server>:<port>/"
    - npm -g config set registry "http://registry.npmjs.org/"
 - *Clear*:
    - npm -g config delete proxy
    - npm -g config delete https-proxy
    - npm -g config delete registry

 2.Windows:
 - *Add*:
    - call npm -g config set proxy "http://server:port/"
    - call npm -g config set https-proxy "https://server:port/"
    - call npm -g config set registry "http://registry.npmjs.org/"
 - *Clear*:
    - call npm -g config delete proxy
    - call npm -g config delete https-proxy
    - call npm -g config delete registry
 
 Result confirm:npm -g config list / npm config -l
 https://qiita.com/tenten0213/items/7ca15ce8b54acc3b5719
 favicon make: http://favicon.7zone.org/
 
##### Libs:
 - Gitosis: easy to manage the public keys for git server/client.
 - Gitolit: easy to append version control permission management like svn.



