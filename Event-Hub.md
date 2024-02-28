# Overview
Measurements are provided through an [API](Hydro-API) and as a change feed through an Event Hub.

This page describes the Event Hub.

An event hub allows the caller to listen to additions, deletions and changes of measurements as a stream of events.

# Endpoint, Authentication & Authorization
To get access to the event hub the following is needed
 - Endpoint URL of the event hub
 - An access key.
Contact [DMP Support](mailto:support@miljoeportal.dk) for further details.

# Retention
Retention time is currently 5 days, which means that data is kept on the event hub for 5 days after being published. This does not depend on the measurement date, but the creation date.

# Reading from the event hub
Microsoft has excelent documentation on reading from an event hub in many languages such as .NET, Python, Javascript and others.
See [Quickstart: Send events to and receive events from Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-dotnet-standard-getstarted-send?tabs=passwordless%2Croles-azure-portal) for more information.

# Events
All events are published on a single eventhub called 'measurements'
.
3 types of events exists
 - Measurement Added
 - Measurement Value Changed
 - Measurment Deleted

The events can be distuignished by the "EventType" property and consists of a subset of the following properties

| Property | | Measurement Added | Measurement Value Changed | Measurement Deleted |
|:---------:|:------:|:-------------:|:------:|:------:|
| EventType | | "MeasurementAdded"  | "MeasurementValueChanged" | "MeasurementDeleted" |
| stationId |      |x|x |x|
|operatorStationId |    |x|x |x|
|measurementPointNumber    |   |x|x |x|  
|examinationTypeSc | |x|x |x|
|measurementDateTime | |x |x |x | 
|loggerId |   |x | |   
|parameterSc |   |x | | 
|unitSc |   |x | | 
|formulaId | |x | | |  
|result | |x |x |  | 
|reasonCodeSc | |x |x | | 

The meaning of the individual properties can be found on the [API](Hydro-API) page.

# Filtered data
To avoid excessive amounts of date during datea migration, the following rules apply
 - All deletes are published to the event hub
 - All updated are published to the event hub
 - New measurements are published to the event hub if the measurement date is less than 180 days ago. This is around 6 months.


