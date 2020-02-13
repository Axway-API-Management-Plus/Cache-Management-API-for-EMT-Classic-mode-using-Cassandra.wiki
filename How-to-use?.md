# Welcome to the demo page of Cache-Management-API-for-EMT-Classic-mode-using-Cassandra

Here we have some examples how to use scripts to solve complex issue.

### Throttling in EMT mode (with docker's or pod's)
We will discuss a example how to do throttling using these scripts. This is very useful in case of docker or Kubernetes mode.

![Policy]( https://github.com/Axway-API-Management-Plus/Cache-Management-API-for-EMT-Classic-mode-using-Cassandra/blob/master/lib/images/Policy.PNG )


### Create a KPS table with the required Schema
![Kps]( https://github.com/Axway-API-Management-Plus/Cache-Management-API-for-EMT-Classic-mode-using-Cassandra/blob/master/lib/images/Kps.PNG )

### We updated our scripts according to the KPS Schema

 

### "Read a record"

===================================================

from com.vordel.kps import Table, ObjectNotFound

def invoke(msg):
data = msg.get("data")
try:
record = Table.readRecord("throttling", data)

except ObjectNotFound:

return False
return True

====================================================

 

### "Create new Record"

=====================================================

from java.util import HashMap
from com.vordel.kps import Table, ObjectExists

def invoke(msg):
data = msg.get("data")
TTL = int (msg.get("TTL"))
recordhash = HashMap()

recordhash.put("id", data)

recordhash.put("data", data)
recordhash.put("Actual_Hits", 1)
recordhash.put("Total_Hits", 10)

try:
recordhash = Table.createRecord("throttling", recordhash, TTL)

except ObjectExists:

return False
return True

=================================================

 

### "Update a record"

===================================================

from java.util import HashMap
from com.vordel.kps import Table, ObjectNotFound

def invoke(msg):
data = msg.get("data")
id = msg.get("id")
TTL = int(msg.get("TTL"))
updated = int(msg.get("update"))
updated = updated + 1
record = HashMap()
record.put("id", id)

record.put("data", data)

try:
record = Table.readRecord("throttling", id)

record.put("Actual_Hits", updated)

record = Table.updateRecord("throttling", record, TTL)


except ObjectNotFound:

return False
return True

==============================================

Like in the "Throttling Filter" allow 10 messages in very 60 seconds (1 minute) based on the url(http.request.incoming.path).

![Throttling]( https://github.com/Axway-API-Management-Plus/Cache-Management-API-for-EMT-Classic-mode-using-Cassandra/blob/master/lib/images/Throttling_Filter.PNG )

Now this same use case is replicated in the policy.

![Kps]( https://github.com/Axway-API-Management-Plus/Cache-Management-API-for-EMT-Classic-mode-using-Cassandra/blob/master/lib/images/Kps.PNG )

Where id and data has the data of the url and "Total_Hits" of hits allowed is 10 message and as TTL (Time To Live) value is set to 60 seconds, hence it corresponds to the same setting of the throttling filter mentioned above.

To keep the count of current number of hits we have the column "Actual_Hits" which we increment each time when the API is called. When the Actual_Hits and Total_Hits get same value (in my demo the limit was 10) then we have reached the throttling limit and further hits will be blocked till the TTL (60 seconds is not completed).

### This is just an example you can create more complex logic based on your requirements

 

