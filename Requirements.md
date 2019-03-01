# EC-TOPdesk requirements

## Overview

TOPdesk (https://www.topdesk.com) is a software company based in the Netherlands that provides call and service integration management software, either for a SaaS or hosted solution.

## Expected Features

EC-TOPdesk is intended to allow the management of TOPdesk Change Request module through Electric Flow. The basic planned expected features are:

* Create Change Request
* Check Change Request Status
* Update Change Request Status
* Update Tasks Statuses
* Get list of Change Requests

In addition to those features, we expect a bi-directional integration from TOPdesk itself to allow for the release of a gate

## Procedures Sepcifications

### Configuration

Like many of the other ElectricFlow plugins, a configuration allows the user to specify information to connect to theTOPdesk instance:

| Parameter | Required | Type | Default | Description |
|---|---|---|---|---|
| Configuration Name | Yes | entry | | Name of the configuration |