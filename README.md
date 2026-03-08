
# Google Dorking Complete Cheat Sheet

## Operators

site: restrict domain
filetype: filter type
ext: extension
inurl: text in url
intitle: title search
intext: body search
allintitle:
allinurl:
allintext:
cache:
related:
info:
link:
inanchor:
-keyword exclude

## Login / Admin

inurl:login
inurl:admin
intitle:"login"
intitle:"dashboard"

## Files

filetype:sql
filetype:env
filetype:log
filetype:bak
filetype:zip
filetype:tar
filetype:gz
filetype:xlsx
filetype:pdf
filetype:docx
filetype:csv

## Index of

intitle:"index of"
intitle:"index of /backup"
intitle:"index of /admin"

## Cloud

site:s3.amazonaws.com
site:blob.core.windows.net
site:drive.google.com

## Tokens

"api_key"
"secret_key"
"access_token"
"authorization bearer"

## Cameras

intitle:"webcam"
intitle:"network camera"

## Git leaks

intitle:"index of" .git
intitle:"index of" ".env"
intitle:"index of" config.php

## Combined

site:example.com filetype:pdf
site:example.com inurl:admin
site:example.com intitle:index of
site:example.com ext:sql
