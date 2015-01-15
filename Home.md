# UCLDC API

# DRAFT

## Obtain API key

To request an API key, email ucldc@ucop.edu or your campus contact?

## Use API key

Supply the `x-api-key` http header

```
curl -H 'x-api-key: xxxyyyzzz' "https://registry.cdlib.org/solr/query/?q=fred"
```

## Fields and indexes

NOTE: Subject to change; (link to the solr schema on the production branch)

 * __repository_name__
 * __url_item__
 * __description__
 * __description_ss__
 * __repository__
 * __title__
 * __title_ss__
 * __collection_name__
 * __collection__
 * __extent__
 * __extent_ss__
 * __date__
 * __date_ss__
 * __type__
 * __type_ss__
 * __id__
 * ___version___
 * __timestamp__


