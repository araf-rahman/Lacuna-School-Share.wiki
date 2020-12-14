# Data Portal Usage Analytics Tracking

## Analytics accounts

* Google Analytics can be accessed by logging into NV Data Store google account (credentials in Last Pass)
* NV Data Store should contain 3 Analytics projects, one for each environment: DEV, STAGING and PROD
* Analytics project IDs for each environment should match what is shown in app.env.json

## Adding custom dimensions and metrics

### Add to code using the following snippet:

`_$window.ga('set', '[dimensionName]', '[dimensionValue]');`