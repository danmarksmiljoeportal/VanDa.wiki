# Overview

Measurements are provided through an [API](Hydro-API) and as data streamed through an Event Hub.

This page describes the Event Hub.

# Endpoint, Authentication & Authorization
To get Access to the event hub the following is needed
 - Endpoint URL
 - An API key
Contact (DMP Support)(mailto:support@miljoeportal.dk) for further details.

# Events

| Property | Meaning / Type || MeasurementAdded | MeasurementValueChanged | MeasurementDeleted |
|:---------:|:------:|:------:|:-------------:|:------:|:------:|
| stationId |   |   |x|x |x|
|operatorStationId | |   |x|x |x|
|measurementPointNumber |   |   |x|x |x|  
|examinationTypeSc | Stancode|     |x|x |x|
|measurementDateTime | DateTimeOffset of the measurement  |  |x |x |x | 
|loggerId |   | |x | |   
|parameterSc | Stancode of parameter  |  |x | | 
|unitSc | Stancode of unit  |  |x | | 
|formulaId | string  |  |x | | |  
|result | float  |  |x |x |  | 
|reasonCodeSc | Stancode of reason/method | |x |x | | 


