##  Редирект всех страниц с http:// на https://

Редирект всех страниц с **http://** на **https://**, в том числе и с **http://www** на **https://**

### вариант 1
RewriteEngine On
RewriteCond %{SERVER_PORT} !^443$
RewriteRule .* https://%{SERVER_NAME}%{REQUEST_URI} [R=301,L]

или, если первый вариант не поможет, воспользуйтесь вторым вариантом:

### вариант 2
RewriteEngine On
RewriteCond %{HTTPS} =off 
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [QSA,L]


если все варианты не помогли и возникает **циклическая переадресация**:

### вариант 3
`RewriteEngine On`
`RewriteCond %{HTTPS} off`
`RewriteCond %{HTTP:X-Forwarded-Proto} !https`
`RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]`