# Prism REST API v2.2

The Prism REST API provides simple, secure, read-only access to your account's data in [JSON](http://www.json.org/) format via HTTP GET requests over HTTPS.

# Changelog

### 2.2
 * add [Insight Configuration](#insight-configurations) endpoints
 * add [Insight](#insights) endpoints

### 2.1

 * add [Cameras](#cameras) endpoints
 * add [Report Configurations](#report-configurations) endpoints
 * add [Reports](#reports) endpoints
 * add [Report Data](#report-data) endpoints
 * allow some query parameters in the [object api](#object-api) to be repeated
 * add new query parameters to [Sites](#sites) endpoints

### 2.0

##### Backwards incompatible changes

 * remove Tripwire Types endpoints and properties (replaced by [Zones](#zones) endpoints)
 * remove People Counts endpoint (replaced by [Data](#data-api) endpoints)

##### Backwards compatible changes

 * add [Zones](#zones) endpoints
 * add [Data](#data-api) endpoints

### 1.1

 * allow the `start` & `stop` query parameters on  the People Count endpoint to be specified without timezone information to automatically use the site's local timezone
 * add optional `exclude_imputed` query parameter to People Count endpoint
 * add optional `timezone_mode` query parameter to People Count endpoint

### 1.0

 * First stable release of the Prism API.

# Versioning

The Prism API adheres to the [SemVer](http://semver.org/) standard to provide stability to clients integrating with the API.

All urls in the Prism API include the API major version. The base of all urls of version 2 of the API is `https://api.prism.com/v2/`. Version 1 of the API is deprecated but still supported, its endpoints are not covered by this document but can be found at `https://api.prism.com/v1/`.

The major version number will be incremented after backward incompatible changes are introduced to the API. A deprecation period will be provided to allow clients to transition from old versions of the API to newer ones.

### Backward compatible changes:

* Adding new endpoints to the API
* Exposing new HTTP methods on existing endpoints
* Adding new properties to existing responses
* Changing query parameters from required to optional

### Backward incompatible changes:

* Renaming or removing endpoints
* Renaming, removing, or altering properties of responses
* Removing HTTP methods on existing endpoints

# Authentication

To authenticate to the API, your API key must be included in the HTTP Authorization header. The key should be prefixed by the string literal `Token`, with whitespace separating the two strings. Only access via HTTPS is allowed.

For example:

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/"
```

Where `<key>` is to be replaced with your API key. Requests that fail to authenticate will receive a HTTP 401 Unauthorized response.

Keep your key private!

# Errors

The Prism API uses the following [HTTP standard](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) error response status codes:

| Status Code | Meaning |
|------------|---------|
| 400        | Bad Request -- The request was invalid or cannot be otherwise served. An accompanying error message will explain further |
| 401        | Unauthorized -- Your API key is wrong |
| 403        | Forbidden -- The request is understood, but it has been refused or access is not allowed. | 
| 404        | Not Found -- The URI requested resource does not exist. | 
| 500        | Internal Server Error -- Something is wrong with our stack. Please try again later. |
| 504        | Gateway Timeout -- Something is wrong with our stack. Please try again later. |

The body of all 4** error responses will be a JSON dictionary describing the error. For example, the body of a 403 Forbidden error response might be:

```json
{
    "error_status_code": 403,
    "error_messages": [
        "you do not have permission to access the requested resource"
    ]
}
```

The body of 5** error responses will vary and should not be relied on to match any given format.

# Sections of the API

The API is broken down into three classes of endpoints.

| Base URL      | Description | Details |
|---------------|-------------| ------- |
| `/`           | API Root | [API Root](#api-root) |
| `/accounts/`  | Object API | [Objects](#object-api) |
| `/data/`      | Data API | [Data](#data-api) |

# API Root

Acccessing the root of the API, `/`, will return an object describing the current state of the API.

### Properties

| Name         | Type   | Description       |
|--------------|--------|-------------------|
| accounts_url | string | Permalink to list of accessible Accounts. |
| data_url     | string | Permalink to root of data API. |
| version      | string | The current version of the API. API versioning follows the [SemVer](http://semver.org/) standard. |

#### Example: retrieve current state of the api

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/"
```

```json
{
    "accounts_url": "https://api.prism.com/v2/accounts/",
    "data_url": "https://api.prism.com/v2/data/",
    "version": "2.2.0+2016-12-01.1.bc0da20"
}
```

# Object API

## Overview

| URL                                         | Description | Details |
|---------------------------------------------|-------------| ------- |
| `/accounts/`                                | List of all Accounts your API key provides access to. | [Accounts](#accounts) |
| `/accounts/:account_id/`                    | Details of a specific Account. | [Accounts](#accounts) |
| `/accounts/:account_id/sites/`              | List of all Sites for a specific Account. | [Sites](#sites) |
| `/accounts/:account_id/sites/:side_id/`     | Details of a specific Site. | [Sites](#sites) |
| `/accounts/:account_id/zones/`              | List of all Zones for a specific account. | [Zones](#zones) |
| `/accounts/:account_id/zones/:zone_id/`     | Details of a specific Zone. | [Zones](#zones) |
| `/accounts/:account_id/cameras/`            | List of all Cameras for a specific account. | [Cameras](#cameras) |
| `/accounts/:account_id/cameras/:camera_id/` | Details of a specific Camera. | [Cameras](#cameras) |
| `/accounts/:account_id/report-configurations/`          | List of all Report Configurations for a specific Account. |[Report Configurations](#report-configurations) |
| `/accounts/:account_id/report-configurations/:report_config_id/` | Details of a specific Report Configuration. | [Report Configurations](#report-configurations) |
| `/accounts/:account_id/report-configurations/:report_config_id/reports/` | List of all Reports for a Report Configuration for a specific Account. | [Reports](#reports) |
| `/accounts/:account_id/report-configurations/:report_config_id/reports/:report_id/` | Details of a specific Report. Contains a [data API](#report-data) underneath it. | [Reports](#reports) |
| `/accounts/:account_id/insight-configurations/`          | List of all Insight Configurations for a specific Account. |[Insight Configurations](#insight-configurations) |
| `/accounts/:account_id/insight-configurations/:insight_config_id/` | Details of a specific Insight Configuration. | [Insight Configurations](#insight-configurations) |
| `/accounts/:account_id/insight-configurations/:insight_config_id/insights/` | List of all Insights for an Insight Configuration for a specific Account. | [Insights](#insights) |
| `/accounts/:account_id/insight-configurations/:insight_config_id/insights/:insight_id/` | Details of a specific Insight | [Insights](#insight) |



## Accounts

#### Endpoints

| URL                      | Description |
|--------------------------|--------------------|
| `/accounts/`             | List of all Accounts your API key provides access to. |
| `/accounts/:account_id/` | Details of a specific Account. |

### Query Parameters

| Name | Format | Description |
|------|--------|-------------|
| name | string | Only consider Accounts with this name. May be repeated. |

### Responses

Either an array of Account objects, or a single Account object. Each Account object has the following properties:

| Name        | Type    | Description |
|-------------|---------|-------------|
| id          | integer | A unique identifier over all Account resources. |
| name        | string  | The human-readable name. |
| sites_url   | string  | Permalink of list of Sites for the Account. |
| url         | string  | Permalink for the Account. Also functions as a unique identifier over all resources, regardless of type. |
| zones_url   | string  | Permalink of list of Zones available for the Account. |
| cameras_url | string  | Permalink of list of Cameras available for the Account. |


#### Example: list accounts

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/"
```

```json
[
    {
        "id": 1,
        "name": "Project Runway",
        "sites_url": "https://api.prism.com/v2/accounts/1/sites/",
        "url": "https://api.prism.com/v2/accounts/1/",
        "zones_url": "https://api.prism.com/v2/accounts/1/zones/",
        "cameras_url": "https://api.prism.com/v2/accounts/1/cameras/"
    }
]
```

## Sites

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/sites/`          | Array of all Sites for a specific Account. |
| `/accounts/:account_id/sites/:side_id/` | Details of a specific Site. |

#### Query Parameters

| Name            | Format  | Description |
|-----------------|---------|-------------|
| defined_zone_id | integer | Only consider Sites that define this Zone. |
| external_id     | string  | Only consider Sites with this external_id. May be repeated. |
| name            | string  | Only consider Sites with this name. May be repeated. |
| timezone        | string  | Only consider Sites with this IANA timezone. May be repeated.|
| city            | string  | Only consider Sites with this city. May be repeated. |
| province        | string  | Only consider Sites with this state/province. May be repeated. |
| country_code    | string  | Only consider Sites with this country code. May be repeated. |
| postal_code     | string  | Only consider Sites with this postal code. May be repeated. |
| label           | string  | Only consider Sites with this label. May be repeated. |

### Responses

Either an array of Site objects, or a single Site object. Each Site object has the following properties:

| Name              | Type    | Description |
|-------------------|---------|-------------|
| address | json object | The physical street address of the Site. |
| business_hours | json object | The hours the Site is open. |
| entry_zone_id | integer | The id of the defined Zone with name `entry`, if it exists. Else, `null`. |
| entry_zone_url | string | Permalink to the defined Zone with name `entry`, if it exists. Else, `null`. | 
| defined_zones_url | string  | Permalink of list of Zones defined for the Site. |
| defined_zone_ids  | array of integers | Array of id's of Zones defined for the Site. |
| external_id       | integer | A string identifier provided by the customer. |
| id                | integer | A unique identifier over all Site resources. |
| name              | string  | The human-readable name. |
| reference_image_url | string | Publicly-accessible url of the configured reference image for the Site. |
| timezone          | string  | Site timezone. Example: `Europe/London`. For a list of possible timezones, please see the [IANA TimeZone Database](https://www.iana.org/time-zones).  |
| url               | string  | Permalink for the Site. Also functions as a unique identifier over all resources, regardless of type. |
| labels            | array of strings | Array of names of labels associated with this Site. |
| cameras_url       | string | Permalink of list of Cameras in this Site. |


#### Example: retrieve details for a site

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/sites/2/"
```

```json
{
    "address": {
        "line1": "799 Market St",
        "line2": "8th Floor",
        "city": "San Francisco",
        "postal_code": "94103",
        "province": "California",
        "country_code": "US"
    },
    "business_hours": {
        "monday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "tuesday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "wednesday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "thursday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "friday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "saturday": {
            "close": "21:00:00",
            "open": "09:00:00"
        },
        "sunday": {
            "close": "21:00:00",
            "open": "09:00:00"
        }
    },
    "defined_zone_ids": [4, 5, 32],
    "defined_zones_url": "https://api.prism.com/v2/accounts/1/zones/?defined_in_site_id=2",
    "entry_zone_id": 5,
    "entry_zone_url": "https://api.prism.com/v2/accounts/1/zones/5/",
    "external_id": "myid",
    "id": 2,
    "name": "Prism Office",
    "reference_image_url": "https://prism-norcal-production.s3.amazonaws.com/1/site-reference-image/2/2015-05-12T15%3A46%3A36.674575%2B00%3A00.jpg?Signature=WmiUCxuR8QbyoJEbeioVO4R%2BOcs%3D&Expires=1435881600&AWSAccessKeyId=AKIAIZG2QTIRLDNE4BIA",
    "timezone": "US/Pacific",
    "url": "https://api.prism.com/v2/accounts/1/sites/2/",
    "labels": [
    	"HQ",
	    "Office"
  	],
    "cameras_url": "https://api.prism.com/v2/accounts/1/cameras/?site_id=2"
}
```

## Zones

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/zones/`          | List of all Zones for a specific Account. |
| `/accounts/:account_id/zones/:zone_id/` | Details of a specific Zone. |

#### Query Parameters

| Name               | Format  | Description |
|--------------------|---------|-------------|
| defined_in_site_id | integer | Only consider Zones defined in this Site. |
| name               | string  | Only consider Zones with this name. May be repeated. |

### Responses

Either an array of Zone objects, or a single Zone object. Each Zone object has the following properties:

| Name             | Type    | Description |
|------------------|---------|-------------|
| defined_in_sites_url | string | Permalink of list of Sites that define this Zone. |
| defined_in_site_ids  | array of integers | Array of id's of Sites which define this Zone. |
| id                   | integer | A unique identifier for resources of this type. |
| name                 | string  | The human-readable name. |
| url                  | string  | Permalink for the Zone. Also functions as a unique identifier over all resources, regardless of type. |

#### Example: retrieve details for a zone

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/zones/2/"
```

```json
{
    "defined_in_site_ids": [8, 9],
    "defined_in_sites_url": "https://api.prism.com/v2/accounts/10/sites/?defined_zone_id=2",
    "id": 2,
    "name": "entry",
    "url": "https://api.prism.com/v2/accounts/10/zones/2/"
}
```

## Cameras

#### Endpoints

| URL                                         | Description |
|---------------------------------------------|-------------|
| `/accounts/:account_id/cameras/`            | List of all Cameras for a specific Account. |
| `/accounts/:account_id/cameras/:camera_id/` | Details of a specific Camera. |

#### Query Parameters

| Name               | Format  | Description |
|--------------------|---------|-------------|
| name               | string  | Only consider Cameras with this name. May be repeated. |
| label              | string  | Only consider Cameras with this label. May be repeated. |
| site_id            | integer | Only consider Cameras in this site. May be repeated. |

### Responses

Either an array of Camera objects, or a single Camera object. Each Camera object has the following properties:

| Name                 | Type    | Description |
|----------------------|---------|-------------|
| id                   | integer | A unique identifier for resources of this type. |
| name                 | string  | The human-readable name. |
| url                  | string  | Permalink for the Camera. Also functions as a unique identifier over all resources, regardless of type. |
| image_url            | string  | Reference image for the camera. Not a permanent link; auto-expires in one hour.|
| site_id              | integer | A unique identifier for Site associated with this Camera. `null` if no associated site. |
| site_name            | string  | The human-readable name for Site associated with this Camera. `null` if no associated site. |
| site_url             | string  | Permalink of Site associated with this Camera. `null` if no associated site. |
| labels               | array of strings | Array of names of labels associated with this Camera. |

#### Example: retrieve details for a camera

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/cameras/8/"
```

```json
{
    "id": 8,
    "name": "Kitchen Area",
    "url": "https://api.prism.com/v2/accounts/1/cameras/8/",
    "image_url": "https://prism-norcal-qa.s3.amazonaws.com/10/views/110/background/2013/02/14/110-background-20130214T214419.419000Z.jpg?Signature=yy%2FwzZAg0dQZ7FP5bZNzGyd29jk%3D&Expires=1452384000&AWSAccessKeyId=AKIAIZG2QTIRLDNE4BIA",
    "labels": [
        "Food",
        "Fridge"
    ],
    "site_id": 2,
    "site_name": "The Office",
    "site_url": "https://api.prism.com/v2/accounts/1/sites/2/"
}
```
## Report Configurations

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/report-configurations/`          | Array of all Report Configurations for a specific Account. |
| `/accounts/:account_id/report-configurations/:report_config_id/` | Details of a specific Report Configuration. |


### Responses

Either an array of Report Configuration objects, or a single Report Configuration object. Each Report Configuration object has the following properties:


| Name              | Type    | Description |
|-------------------|---------|-------------|
| id                | integer | A unique identifier over all Report Configuration resources. |
| name              | string  | Human-readable name. |
| url               | string  | Permalink for the Report Configuration. |
| reports_url               | string  | Permalink for all Reports associate with the Report Configuration. |


#### Example: Retrieve details for a Report Configuration

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/report-configurations/2/"
```

```json
{
    "id": 2,
    "name": "Entry Count for Prism Office",
    "url": "https://api.prism.com/v2/accounts/1/report-configurations/2/",
    "reports_url": "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/"
}
```

## Reports

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/report-configurations/:report_config_id/reports/` | Array of all Reports for a Report Configuration for a specific Account. |
| `/accounts/:account_id/report-configurations/:report_config_id/reports/:report_id/` | Details of a specific Report. |


### Responses

Either an array of Report objects, or a single Report object. Each Report Configuration object has the following properties:


| Name              | Type    | Description |
|-------------------|---------|-------------|
| id                | integer | A unique identifier over all Report Configuration resources. |
| by_period_data_url | string | Permalink to the data included with this Report where data is grouped by the specified `period` query param. |
| by_region_data_url | string | Permalink to the data included with this Report where data is grouped by the specified `region` query param. |
| start_date   | ISO date as string | Naive date indicating the first date from which data is included in the report. |
| stop_date    | ISO date as string | Naive date indicating the last date from which data is included in the report.  |
| url               | string  | Permalink for the Report. |


#### Example: Retrieve details for a Report 
```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/”
```

```json
{
    "id": 2,
    "by_period_data_url": "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/data/by-period/",
    "by_region_data_url": "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/data/by-region/",
    "start_date": "2014-01-01",
    "stop_date": "2014-01-31",
    "url": "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/"
}
```

## Report Data

### Data by-period

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/report-configurations/:report_config_id/reports/:report_id/data/by-period/` | Data contained within a specific Report, where data is grouped by time period specified `period` |

#### Query Parameters

| Name            | Format  |  Default   | Description |
|-----------------|---------|------------|-------------|
| format_type     | string  | `json`     | Format of body of response. Allowed formats: `json` or `csv`. |
| period          | string  | _required_ | Interval of time to group results by. Allowed intervals: `minute-15`, `hour`, or `day`. |

### Data by-region

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/report-configurations/:report_config_id/reports/:report_id/data/by-region/` | Data contained within a specific Report, where data is grouped by specified `region` |

#### Query Parameters

| Name            | Format  |  Default   | Description |
|-----------------|---------|------------|-------------|
| format_type     | string  | `json`     | Format of body of response. Allowed formats: `json` or `csv`. |
| region          | string  | _required_ | Physical region to group results by. Allowed regions: `site`, `province` or `country`. |

### JSON Formatted Response

```
{
    "columns": [<column 1 header as str>, <column 2 header as str>, ...],
  "rows": [
    [<cell 1x1 value as int/float/str>, <cell 1x2 value as int/float/str>, ...],
    [<cell 2x1 value as int/float/str>, <cell 2x2 value as int/float/str>, ...],
  ]
}
```
### CSV Formatted Response

```
<column 1 header>,<column 2 header>, ...
<cell 1x1 value>,<cell 1x2 value>, ...
<cell 2x1 value>,<cell 2x2 value>, ...

```

#### Examples
```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/data/by-period/?period=day”
```

```
{
  "columns": 'Time Period', 'State/Province', 'Country', 'Entry Count'],
  "rows": [
    ["2015-01-02", 'Site 1', 'CA', 'USA', 4],
    ["2015-01-02", 'Site 2', 'NY', 'USA', 2],
    ["2015-01-03", 'Site 1', 'CA', 'USA', 2],
    ["2015-01-03", 'Site 2', 'NY', 'USA', 16],
  ],
}
```

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/report-configurations/2/reports/1/data/by-region/?region=province&format_type=csv”
```

```
State/Province,Country,Entry Count
CA,USA,6
NY,USA,18
```

## Insight Configurations

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/insight-configurations/`          | Array of all Insight Configurations for a specific Account. |
| `/accounts/:account_id/insight-configurations/:insight_config_id/` | Details of a specific Insight Configuration. |


### Responses

Either an array of Insight Configuration objects, or a single Insight Configuration object. Each Insight Configuration object has the following properties:


| Name              | Type    | Description |
|-------------------|---------|-------------|
| id                | integer | A unique identifier over all Insight Configuration resources. |
| name              | string  | Human-readable name. |
| url               | string  | Permalink for the Insight Configuration. |
| insights_url               | string  | Permalink for all Insights associate with the Insight Configuration. |


#### Example: Retrieve details for a Insight Configuration

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/insight-configurations/2/"
```

```json
{
    "id": 2,
    "name": "Weekly activity",
    "url": "https://api.prism.com/v2/accounts/1/insight-configurations/2/",
    "insights_url": "https://api.prism.com/v2/accounts/1/insight-configurations/2/insights/"
}
```

## Insights

#### Endpoints

| URL                                     | Description |
|-----------------------------------------|-------------|
| `/accounts/:account_id/insight-configurations/:insight_config_id/insights/` | Array of all Insights for a Insight Configuration for a specific Account. |
| `/accounts/:account_id/insight-configurations/:insight_config_id/insights/:insight_id/` | Details of a specific Insight using id. |
| `/accounts/:account_id/insight-configurations/:insight_config_id/insights/:week_start/` | Details of a specific Insight using start date of the week in ISO. |


### Responses

Either an array of Insight objects, or a single Insight object. Each Insight Configuration object has the following properties:


| Name              | Type    | Description |
|-------------------|---------|-------------|
| id                | integer | A unique identifier over all Insight Configuration resources. |
| week_start_date   | ISO date as string | Naive date indicating the first date from which data is included in the insight. |
| week_stop_date    | ISO date as string | Naive date indicating the last date from which data is included in the insight.  |
| url               | string  | Permalink for the Insight. |
|image_url | url | Publicly-accessible url of the image that represents the insight. 


#### Example: Retrieve details for a Insight 
```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/accounts/1/insight-configurations/2/insights/1/”
```

```json
{
    "id": 2,
    "week_start_date": "2014-01-01",
    "week_stop_date": "2014-01-07",
    "url": "https://api.prism.com/v2/accounts/1/insight-configurations/2/insights/1/",
    "image_url": "https://prism-norcal-qa.s3.amazonaws.com/1/insight-config/2/insights/2014/01/07/110-background-20130214T214419.419000Z.jpg?Signature=yy%2FwzZAg0dQZ7FP5bZNzGyd29jk%3D&Expires=1452384000&AWSAccessKeyId=AKIAIZG2QTIRLDNE4BIA"
}
```


# Data API

## Metrics

A data metrics defined what type of data is being queried from the API. Not every metric is available on every endpoint. Available metrics include:

 * `count`
 * `avg_dwell`
 * `avg_occupancy`

## Business Hours

If the client would like the data queries to only consider data in for the business hours of the Site(s) in question, they may specify `business_hours_only=True`. This has the following effect on the data queries:

 * queries whose time range is fully within business hours are unaffected
 * for queries whose time range is partially within business hours and partially outside of business hours, only the values within business hours will be considered.
 * for queries whose time range is fully outside of business hours, values will be returned as `null`.

## Datetimes and Timezones

The client must use the query parameters `start` and `stop` to specify the range of time they would like the data quer(y/ies) to extend over. The following applies to the `start` and `stop` parameters:

 * they must be specified in ISO 8601 format
 * they may include timezone information. If they don't, then the timezone of the Site being queried will be assumed.
 * they must be 'snapped' to the 15-minutes (or, in the case of the `/by-time/` endpoint, the `period`). For example: `2015-01-07T09:45:00` is an acceptable value, while `2015-01-07T09:49:56` is not.

## Daylight Savings Time Transitions

Working in local timezones that have DST transitions introduces a 'missing hour' and a 'duplicate hour'. The 'missing hour' occurs in the spring in the northern hemisphere, while the 'duplicate hour' occurs in the fall.

If the client chooses to specify a `start` or a `stop` value without a timezone (thus requesting the Site's timezone be used), if that value cannot be converted into a specific moment in time, a 400 error will be returned. For example, specifying a time of `2014-11-02T01:30:00` for a Site in `US/Pacific` timezone is ambiguous, since this time occurred twice. Similarly, specifying `2015-03-08T02:30:00` for a Site in `US/Pacific` timezone does not make sense, as this time never occurred.

For `/by-time/` queries with period `hour` or `minute-15` that extend over a DST transition, results in the 'missing hour' will have value `null`. Results in the 'duplicate hour' will be aggregated together.

## Endpoint Overview

| URL                      | Description | Supported Metrics | Details |
|--------------------------|-------------|-------------------| ------- |
| `/data/`                 | Data from a specific time and a specific defined Zone. | `count` | [Basic data query](#basic-data-query) |
| `/data/by-time/`         | Data from a specific defined Zone, over a range of times. | `count`, `avg_dwell`, `avg_occupancy` | [Query over a range of time](#query-over-a-range-of-time) |
| `/data/by-site/` | Data from a specific time and Zone, over a list of Sites. | `count` | [Query over multiple Sites](#query-over-multiple-sites)|
| `/data/by-zone/` | Data from a specific time and Site, over a list of Zones. | `count` | [Query over multiple Zones](#query-over-multiple-zones)|

## Basic data query

#### Endpoint

| URL                  | Description |
|----------------------|-------------|
| `/data/`             | Data from a specific time and a specific defined Zone. |

#### Query Parameters

| Name            | Format  |  Default | Description |
|-----------------|---------|----------|-------------|
| business_hours_only | boolean | `false` | Whether to only consider values from within business hours. |
| metric          | string | *required, may be repeated* | Only one metric currently available: `count` |
| site_id | integer | *required* | Identifies the Site to query for. |
| start   | ISO datetime as string | *required* | Indicates when to start the query. Must be 'snapped' to a 15-minute interval. Inclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| stop    | ISO datetime as string | *required* | Indicates when to stop the query. Must be 'snapped' to a 15-minute interval. Exclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| zone_id | integer | *required* | Identifies the Zone to query for. |

#### Response

An object whose keys will corresponds to the requested metrics.

#### Example: retrieve count for a week during business hours for a defined Zone

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/data/?zone_id=1&site_id=2&metric=count&business_hours_only=true
                                    &start=2014-12-01T00:00:00&stop=2014-12-08T00:00:00"
```

```json
{
    "count": 424
}
```

## Query over a range of time

#### Endpoint

| URL                  | Description |
|----------------------|-------------|
| `/data/by-time/`     | Data from a specific defined Zone, over a range of times. |

#### Query Parameters

| Name            | Format  |  Default | Description |
|-----------------|---------|----------|-------------|
| business_hours_only | boolean | `false` | Whether to only consider values from within business hours. |
| metric          | string | *required, may be repeated* | One of `count`, `avg_dwell`, `avg_occupancy`. May be repeated to retrieve multiple types of data in one request. |
| period | string | *required* | Indicates period of time each query should cover. One of `minute-15`, `hour`, or `day`. |
| site_id | integer | *required* | Identifies the Site to query for. |
| start   | ISO datetime as string | *required* | Indicates when to start the query. Must be 'snapped' to the `period`. Inclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| stop    | ISO datetime as string | *required* | Indicates when to stop the query. Must be 'snapped' to the `period`. Exclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| zone_id | integer | *required* | Identifies the Zone to query for. |

#### Response

An array of objects, each object corresponding to having run a query for the requested `metric(s)` over one `period` of time in between the query parameters `start` and `stop`. The `start` and `stop` keys in the returned object will each be ISO 8601 datetimes localized to the timezone of the Site in question.

#### Example: retrieve dwell each hour over a morning

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/data/by-time/?zone_id=1&site_id=2&metric=count&metric=avg_dwell
                                    &period=hour&business_hours_only=true
                                    &start=2014-12-01T07:00:00&stop=2014-12-01T12:00:00"
```

```json
[
    {
        "start": "2014-12-01T07:00:00",
        "stop": "2014-12-01T08:00:00",
        "count": null,
        "avg_dwell": null
    }, {
        "start": "2014-12-01T08:00:00",
        "stop": "2014-12-01T09:00:00",
        "count": 10,
        "avg_dwell": 2.41
    }, {
        "start": "2014-12-01T09:00:00",
        "stop": "2014-12-01T10:00:00",
        "count": 23,
        "avg_dwell": 4.22
    }, {
        "start": "2014-12-01T10:00:00",
        "stop": "2014-12-01T11:00:00",
        "count": 27,
        "avg_dwell": 3.45
    }, {
        "start": "2014-12-01T11:00:00",
        "stop": "2014-12-01T12:00:00",
        "count": 26,
        "avg_dwell": 3.21
    }
]
```

## Query over multiple Sites

#### Endpoint

| URL                      | Description |
|--------------------------|-------------|
| `/data/by-site/` | Data from a specific time and Zone, over a list of Sites. |

#### Query Parameters

| Name            | Format  |  Default | Description |
|-----------------|---------|----------|-------------|
| business_hours_only | boolean | `false` | Whether to only consider values from within business hours. |
| metric          | string | *required, may be repeated* | Only one metric currently available: `count` |
| site_id | integer | *required, may be repeated* | Identifies the Site to query for. May be repeated to retrieve data from multiple Sites in one request. |
| start   | ISO datetime as string | *required* | Indicates when to start the query. Must be 'snapped' to the `period`. Inclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| stop    | ISO datetime as string | *required* | Indicates when to stop the query. Must be 'snapped' to the `period`. Exclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| zone_id | integer | *required* | Identifies the Zone to query for. |

#### Response

An array of objects, each object corresponding to having run a query for the requested metric(s), time period, and Zone for a particular Site. If the Zone is not defined for a particular requested Site, `null` will be returned for all values for that Site.

#### Example: retrieve count data from for a week for three Sites, one of which doesn't define that Zone

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/data/by-site/?zone_id=1&site_id=2&site_id=7&site_id=8&metric=count
                                    &start=2014-12-01T00:00:00&stop=2014-12-08T00:00:00"
```

```json
[
    {
        "site_id": 2,
        "count": 42
    }, {
        "site_id": 7,
        "count": null
    }, {
        "site_id": 8,
        "count": 21
    }
]
```

## Query over multiple Zones

#### Endpoint

| URL                      | Description |
|--------------------------|-------------|
| `/data/by-zone/` | Data from a specific time and Site, over a list of Zones. |

#### Query Parameters

| Name            | Format  |  Default | Description |
|-----------------|---------|----------|-------------|
| business_hours_only | boolean | `false` | Whether to only consider values from within business hours. |
| metric          | string | *required, may be repeated* | Only one metric currently available: `count` |
| site_id | integer | *required* | Identifies the Site to query for. |
| start   | ISO datetime as string | *required* | Indicates when to start the query. Must be 'snapped' to the `period`. Inclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| stop    | ISO datetime as string | *required* | Indicates when to stop the query. Must be 'snapped' to the `period`. Exclusive. If no timezone information is included, the timezone of the site being queried will be used. |
| zone_id | integer | *required, may be repeated* | Identifies the Zone to query for. May be repeated to retrieve data from multiple Zones in one request. |

#### Response

An array of objects, each object corresponding to having run a query for the requested metric(s), time period, and Site for a particular Zone. If the Zone is not defined for a particular requested Site, `null` will be returned for all values for that Zone.

#### Example: retrieve counts for a week from three Zones defined by a particular Site

```curl
curl -H "Authorization: Token <key>"
     "https://api.prism.com/v2/data/by-zone/?site_id=2&zone_id=2&zone_id=18&zone_id=19&metric=count
                                    &start=2014-12-01T00:00:00&stop=2014-12-08T00:00:00"
```

```json
[
    {
        "zone_id": 2,
        "count": 32
    }, {
        "zone_id": 18,
        "count": 10
    }, {
        "zone_id": 19,
        "count": 22
    }
]
```