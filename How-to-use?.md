# Welcome to the demo page of Cache-Management-API-for-EMT-Classic-mode-using-Cassandra

Here we have some examples how to use scripts to solve complex issue.

### Throttling in EMT mode (with docker's or pod's)
We will discuss a example how to do throttling using these scripts. This is very useful in case of docker or Kubernetes mode.



Create a KPS table with the required Schema


We updated our scripts according to the KPS Schema

 

"Read a record"

=========================================================================

from com.vordel.kps import Table, ObjectNotFound

def invoke(msg):
data = msg.get("data")
try:
record = Table.readRecord("throttling", data)

except ObjectNotFound:

return False
return True

============================================================================

 

"Create new Record"

==========================================================================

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

=========================================================================

 

"Update a record"

=========================================================================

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

=====================================================================


This is a good example to use the Cache management API's

 

