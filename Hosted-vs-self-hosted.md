Although the hosted service is sufficient for most needs, hosting your own customized instance of CDOGS may be a better fit in some cases.

For a full list of customizable options, please refer to the [environment variables](https://github.com/bcgov/common-document-generation-service/blob/master/app/README.md#environment-variables).

## Privacy

Our hosted service caches templates and generated documents. If you want to disable caching or don't want to cache on servers outside your control, you can host your own instance instead.

Caching behaviour is controlled by the [Carbone environment variables](https://github.com/bcgov/common-document-generation-service/blob/master/app/README.md#environment-variables). There isn't an explicit variable that directly enables/disables caching, but you can always set the cache directory to `/dev/null`.

## Security

The hosted service requires authentication with the [BC Government Pathfinder SSO service](https://github.com/bcgov/sso-keycloak/wiki). 

If you wish to authenticate with another Keycloak server or realm (or disable it entirely), this can be done by customizing the [Keycloak environment variables](https://github.com/bcgov/common-document-generation-service/blob/master/app/README.md#keycloak-variables) in your own install.

Unauthenticated mode is meant to be run in a already-secured network environment.

## Resource use

While our hosted service is configured to run 2 replicas of CDOGS at any given time, document generation within each of them is single-threaded. 

If your workload calls for generating very large documents, we kindly ask that you host your own instance so that our hosted service is available for all users.
