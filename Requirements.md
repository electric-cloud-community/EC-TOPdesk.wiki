# EC-TOPdesk requirements

## Overview

TOPdesk (https://www.topdesk.com) is a software company based in the Netherlands that provides call and service integration management software, either for a SaaS or hosted solution.

TOPdesk Technical consultant: Theo 

## Expected Features

EC-TOPdesk is intended to allow the management of TOPdesk Change Request module through Electric Flow. The basic planned expected features are:

* Create Change Request
* Check Change Request Status
* Update Change Request Status
* Update Tasks Statuses
* Get list of Change Requests

In addition to those features, we expect a bi-directional integration from TOPdesk itself to allow for the release of a gate

## Plugin Structure

The plugin will be based on [RESTPluginWizard](https://github.com/electric-cloud/RESTPluginWizard) and [PluginWizard](https://github.com/electric-cloud/PluginWizard) to allow for rapid development. It will push to the [ElectricCloud plugin catalog](https://electric-cloud.com/plugins/directory/) once it reaches maturity.

## Procedures Specifications

### createConfiguration

Like many of the other ElectricFlow plugins, a configuration allows the user to specify information to connect to theTOPdesk instance:

| Parameter | Required | Type | Default | Description |
|---|---|---|---|---|
| Configuration Name | :ballot_box_with_check: | entry | | Name of the configuration |
| Description | | | Description of the configuration|
| Instance | :ballot_box_with_check: | | URL to the TOPdesk instance
| user/password | :ballot_box_with_check: | credential| | Provide the login information to the instance. TOPdesk also offers the use of an application token |
| Test Connection | | Checkbox | Yes | Boolean to test the validity of the URL and login/password combination |
| Debug Level | | Dropdown | Error | Level of debugging information available |

### deleteConfiguration

this procedure deletes a previously created configuration and credential

### createChangeRequest

this procedure will create a simple Change Request by using a REST call of type POST on /operatorChanges endpoint
It requires operator access.

| Parameter | Required | Type | Default | Description |
|---|---|---|---|---|
| Configuration Name | :ballot_box_with_check: | entry | | Name of the configuration to use|
| briefDescription | :ballot_box_with_check: | entry | | Title of the Change Request |
| payload | :ballot_box_with_check: | textarea | | Json payload of the Change Request |

### Links

* [TOPdesk API](https://developers.topdesk.com/) documentation
* TOPdesk EC SaaS instance: contact [Laurent](mailto:lrochette@electric-cloud.com) or Theo for access