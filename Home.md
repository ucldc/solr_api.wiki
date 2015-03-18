# UCLDC API

# DRAFT

## Obtain API Authentication Token

To request an API key, email ucldc@ucop.edu or your campus contact?

## Use API Authentication Token

Supply an `X-Authentication-Token` http header

```
curl -H 'X-Authentication-Token: xxxx-xxxx-xxxx-xxxx' "https://registry.cdlib.org/solr/query/?q=fred"
```

## Fields and indexes

https://wiki.library.ucsf.edu/display/UCLDC/Solr+API