This page will show various examples on how to set the scanning scope:

```
Scan a basic domain with 2 sub domains:
python helios.py -u "https://root.evil.domain" --scopes blog.evil.domain,dev.evil.domain
If no links towards these sub domains are found you can use the --urls option to set 3 separate start-urls.

Scan a basic domain including all other domains:
python helios.py -u "https://root.evil.domain" --scopes *.evil.domain

Scan a basic domain including sub domains and other ports on these hosts:
python helios.py -u "https://root.evil.domain" --scope-options cross_port,allow_subdomains

Scan a basic domain and do not allow to change protocol (http->https or https->http):
python helios.py -u "https://root.evil.domain" --scope-options no_cross_schema

Do dangerous stuff:
python helios.py -u "https://root.evil.domain" --scope-options dont_care --scope *.* --maxurls 99999
```