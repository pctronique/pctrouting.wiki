## Comment mettre en place le routage ?

Vous devez mettre dans le dossier qui va utiliser le routage, le fichier ".htaccess" qui devra contenir : 

`

RewriteEngine on

RewriteCond %{REQUEST_FILENAME} !-f

RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]

`

Attention : de bien le mettre dans tous les dossiers qui font un routage personnel. Si vous avez un dossier "admin" avec son propre routage, il devra lui aussi contenir un fichier ".htaccess".