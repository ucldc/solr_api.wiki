# Securing Solr

## Shutting off requestHandlers in solrconfig.xml

Shutdown all request handlers that aren't readonly by adding enable="false" to the <requestHandler> tag. The "select" and "query" handlers are probably all you'll want to leave active. e.g
```
  <requestHandler name="/update" class="solr.UpdateRequestHandler" enable="false">
```
[See SolrConfigXml - enable/disable](https://wiki.apache.org/solr/SolrConfigXml#Enable.2Fdisable_components)

This *should* make the index read only.

## Proxying through nginx

In additions to the above, we proxy access to the Solr index. We are running on elasticbeanstalk and the load balancer provides the ssl connection. nginx then proxies to the Solr http endpoint and adds access control by api key.

The relevant portions of the nginx.conf : 

```nginx
      map $http_upgrade $connection_upgrade {
      	default		"upgrade";
      	""			"";
      }
      
      server {
      	listen 80;
              
        include token_auth;
      
      	location /solr/select {
      		proxy_pass			http://docker/solr/dc-collection/select;
      		proxy_http_version	1.1;
      		proxy_set_header	Connection			$connection_upgrade;
      		proxy_set_header	Upgrade				$http_upgrade;
      		proxy_set_header	Host				$host;
      		proxy_set_header	X-Real-IP			$remote_addr;
      		proxy_set_header	X-Forwarded-For		$proxy_add_x_forwarded_for;
      
      	}

      	location /solr/query {
      		proxy_pass			http://docker/solr/dc-collection/query;
      		proxy_http_version	1.1;
      		proxy_set_header	Connection			$connection_upgrade;
      		proxy_set_header	Upgrade				$http_upgrade;
      		proxy_set_header	Host				$host;
      		proxy_set_header	X-Real-IP			$remote_addr;
      		proxy_set_header	X-Forwarded-For		$proxy_add_x_forwarded_for;
      
      	}

      }
```

The token_auth included file controls access to index by submitting an api key by passing in a request header "X-Authentication-Token" with the user's api key.

token_auth:
```nginx
set $not_authed  1;
if ($http_x_api_key = "user1_token") {
    set $not_authed 0;
}
if ($http_x_api_key = "user2_token") {
    set $not_authed 0;
}
# sections for other users

if ($not_authed) {
    return 403;
}
```

