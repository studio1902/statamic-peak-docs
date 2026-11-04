# robots.txt

Peak generates a `robots.txt` and adds a line to your sites' sitemap. The file is generated through PHP so users with the marketer role can edit the file through the control panel. This means you have to edit the default nginx config Ploi and Forge ships with:

Replace:

```
location = /robots.txt  { access_log off; log_not_found off; }
```

with:

```
location = /robots.txt  { access_log off; log_not_found off; try_files $uri /index.php?$query_string; }
```
