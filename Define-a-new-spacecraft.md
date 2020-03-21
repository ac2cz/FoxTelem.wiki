#Define a new Spacecraft for FoxTelem

Create a file that ends with .MASTER e.g. FOX1A_fm.MASTER is the spacecraft file for the AO-85 flight model. In future don't put a paramater in the filename that will change over time.  e.g. it is hard to change from em for Engineering Model to fm for Flight Model when a new release of the software is distributed.

The data is saved as a [Java Properties File](https://docs.oracle.com/javase/tutorial/essential/environment/properties.html).  In that format each line has a key and a value.  The values are Strings, Integers, Floats or Booleans.

The file must contain the following keys:
|Key|Value|
|---|-----|
|foxId|Integer 1-256|
|name|String|
|displayName|String|
|description|String|

|EXP1=1
|EXP2=0
|EXP3=0
|EXP4=0
|IHU_SN=31
|catalogNumber=0
|hasCanBus=false
|hasImprovedCommandReceiverII=true
|hasModeInHeader=true
|useConversionCoeffs=true
|conversionCurvesFileName=GOLF-T_conversion_curves.csv
localServer=
localServerPort=4000
maxFreqBoundkHz=435810
measurementsFileName=measurements.csv
minFreqBoundkHz=435790
model=0
mpptResistanceError=6.58
mpptSensorOffThreshold=1600
passMeasurementsFileName=passmeasurements.csv
telemetryDownlinkFreqkHz=435800
track=false
useIHUVBatt=false
user_format=4

The file contains several lists of values.  These are all defined in the same way.  A mandatory value must be present which defines how many items there are in the list.  Then a row must be present for each item in the list.  The following lists must be defined:

|Key|Value|
|---|-----|
|numberOfFrameLayouts|Integer|
|numberOfLayouts|Integer|
|numberOfLookupTables|Integer|
|numberOfSources|Integer|

Each list then needs to define all the values. 

For Frame Layouts the following rows are required for each item in the list, where N is the row number starting from 0:
|Key|Value|
|---|-----|
|frameLayoutN.filename|String|
|frameLayoutN.name|String|

For (payload) layouts the following rows are required for each item in the list:
|Key|Value|
|---|-----|
|layoutN.filename|String|
|layoutN.name|String|

For lookup tables the following rows are required for each item in the list:
|Key|Value|
|---|-----|
|lookupTableN.filename|String|
|lookupTableN|String|

For sources the following rows are required for each item in the list:
|Key|Value|
|---|-----|
|sourceN.name|String|
|sourceN.formatName|String|
