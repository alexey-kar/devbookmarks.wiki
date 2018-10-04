##  Редирект всех страниц с http:// на https://

Редирект всех страниц с **http://** на **https://**, в том числе и с **http://www** на **https://**

### вариант 1
> RewriteEngine On  
> RewriteCond %{SERVER_PORT} !^443$  
> RewriteRule .* https://%{SERVER_NAME}%{REQUEST_URI} [R=301,L]  

или, если первый вариант не поможет, воспользуйтесь вторым вариантом:

### вариант 2
> RewriteEngine On  
> RewriteCond %{HTTPS} =off  
> RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [QSA,L]  

если все варианты не помогли и возникает **циклическая переадресация**:

### вариант 3
> RewriteEngine On  
RewriteCond %{HTTPS} off  
RewriteCond %{HTTP:X-Forwarded-Proto} !https  
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

### вариант 4
> RewriteEngine On  
> RewriteCond %{ENV:HTTPS} !on  
> RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301] 

## Редирект на https только выбранной страницы

В примерах ниже редирект настраивается для страницы **login.php**.

### вариант 1
> RewriteEngine On  
> RewriteCond %{HTTPS} =off  
> RewriteCond %{REQUEST_URI} =/login.php  
> RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [QSA,L]  

или

### вариант 2
> RewriteEngine On  
> RewriteCond %{SERVER_PORT} !^443$  
> RewriteCond %{REQUEST_URI} =/login.php  
> RewriteRule .* https://%{SERVER_NAME}%{REQUEST_URI} [R,L]  

## Редирект на https всех страниц, кроме одной

В примере ниже редирект настраивается для страницы **test.php**.

### вариант
> RewriteEngine On  
> RewriteCond %{HTTPS} =off  
> RewriteCond %{REQUEST_URI} !^/test.php  
> RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [QSA,L]  

