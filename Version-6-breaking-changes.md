The problem with the old API surface is that there were a lot of very specific functions which are trying to do multiple things at the same time. 

As of version 6, these functions have been removed:
* `createNewSession(screenName)`
* `trackPurchaseEvent(product, transaction, eventCategory, eventAction)`
* `trackMultiProductsPurchaseEvent(products, transaction, eventCategory, eventAction)`
* `trackMultiProductsPurchaseEventWithCustomDimensionValues(products, transaction, eventCategory, eventAction, dimensionIndexValueDict)`
* `trackScreenViewWithCustomDimensionValues(screenName, dimensionIndexValueDict)`
* `trackEventWithCustomDimensionValues(category, action, optionalValues, dimensionIndexValueDict)`
* `trackEventWithCustomDimensionAndMetricValues(category, action, optionalValues, dimensionIndexValueDict)`

These have been replaced by extending the other track functions to instead take an extra `HitPayload` parameter:

* `trackScreenView(screenName, payload)`
* `trackEvent(category, action, payload, label, value)` - Also note that `trackEvent` no longer takes an `opitionalValues` object
* `trackTiming(category, interval, payload, name, label)`
* `trackException(error, fatal, payload)`
* `trackSocialInteraction(network, action, targetUrl, payload)`

The available `HitPayload` parameters are:

* `products` **Array&lt;Product>** (Optional) Used for ecommerce
* `impressionProducts` **Array&lt;Product>** (Optional) Used for ecommerce
* `impressionList` **string** (Optional) Used for ecommerce
* `impressionSource` **string** (Optional) Used for ecommerce
* `productAction` **ProductAction** (Optional) Used for ecommerce
* `customDimensions` **(CustomDimensionsByIndex \| CustomDimensionsByField)** (Optional)
* `customMetrics` **CustomMetrics** (Optional)
* `utmCampaignUrl` **string** (Optional) Used for campaigns
* `session` **string** (Optional) Only two possible values, "start" or "end". This will either start or end a session.

This will not only cover the scenarios in the removed functions, but also give you a lot more options in how you want to send hit metadata.

With this release, we also have support for a lot more enhanced ecommerce scenarios. Like impressions, and all product actions.