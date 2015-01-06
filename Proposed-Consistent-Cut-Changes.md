The discussion thread for this proposal is [here](https://github.com/IBMStreams/streamsx.hbase/issues/49).

[Consistent Cut](https://www-01.ibm.com/support/knowledgecenter/SSCRJU_3.2.2/com.ibm.streams.dev.doc/doc/consistentregions.html) helps support at-least-once tuple processing.  Follow the link to the knowledge page center for details.

Operators in a consistent region need to handle
* drain (used to ensure that the operator has fully processed all the tuples received so far) 
* checkpoint (used to save operator state, if any) 
* reset (to recover to a consistent state)

###Goal

Our goal is to:
* Make the common case fast.  The common case is when there are no resets; if possible to avoid it, we don't want to encumber that path.
* If a reset occurs, by the next drain, we'd like the HBASE state to be as if the reset had never occurred.  We do not (and cannot) achieve that exactly; in this case, what we actually aim for is that when the drain occurs after a reset, the _latest_ version of each value in the table is the same as it would have been if the reset had never happened.  The proposals below don't achieve this in the case where the consistent region (or another process) includes a Get-Modify-Put where the Get and Put are reading and writing the same entry.  

### Proposal
Below is the proposal on how the operators will be modified. 

### HBASEIncrement
**Code** Disallow in a consistent region.  
**Documentation** HBASEIncrement is not allowed in consistent region.  Incrementing twice (which would happen after a reset) is not sensible behavior.

###HBASEScan
**Code** There are two cases, one in which HBASEScan has an input port, and the second in which it does not. 
* With input port, we'll require that it not be the start of a consistent region.  No special support for drain, reset, or checkpoint.
* With no input port,  need to add permit support so it can handle drain and reset calls properly.   We'll have an internal variable (not exposed as a parameter at this time) to determine how many rows to process per permit acquisition.  We may require that <code>maxThreads</code> is one in a consistent region for this version, and remove that constraint later.  We'll have to checkpoint the current row for all threads.   
**Documentation** On reset, the scan starts from the key where it left off; the table may have changed in the between the checkpoint and the reset.  

###HBASEPut 
**Code** Not allowed as a source in a consistent region.  Ensure the drain empties the buffer.  
**Documentation** Since two identical Puts have the same effect as a single put at the later time, we allow HBASEPut to be in a consistent region.  On drain, any buffered Puts are applies.  No special action happens on reset.

Note that this can result in undesirable behavior, if the consistent region involves a Get-modify-Put.  For example, consider the code below.  It uses HBASEGet to query the value, increments the value, and then Puts the values back in the same place.  If there's a recent, all the rows so modified before the reset will end up being modified twice.  

```
stream<rstring row, rstring value> GetStream = HBASEGet(RowStream) {
     param 
        rowAttrName: "row";
        valueAttrName: "value";
        staticColumnFamily: "all";
        staticColumnQualifier: "all";
}

stream<rstring row, rstring newvalue> ToPut = Functor(GetStream) {
output ToPut:
    newvalue = (rstring)((int32)value + 1);
}
() as put = HBASEPut(ToPut) {
   param
     rowAttrName: "row";
     valueAttrName: "newvalue";
    staticColumnFamily: "all";
     staticColumnQualifier: "all";
}
```
That sort of problem may be avoidable using checkAndPut and some additional logic. 
   
**Alternative** An alternative would be to internally convert every Put to a checkAndPut.  The checkAndPut API calls allows you to Put a value only if an certain cell in the same row has a given value (or doesn't exist).  With this, we could avoid making a change that had already been made.  I did not include it in the proposal because:
* It requires state external to the operator in the HBase table.  This state will probably need to be cleaned up at some point.
* It will likely slow down the normal operations (since the Puts can be batched, but checkAndPut cannot be).
* The algorithm to do it can be implemented entirely in the SPL level, with no special support in the HBASEPut operator.  If that's done, it's clear to the user what extra state is being used, and how and when to clean up is their decision.   

**<Samantha:  Please make sure that this limitation is documented.  Can we also have a sample that demonstrates how the user can get around the problem.  Does it make sense to provide a composite that gets around the problem?) </Samantha>**

Here's an example of what this would look like.  We'd keep a sequence number for each row & column family.  When a tuple arrives for a put:
* If the put is `(r,cf:cq,v)`, instead of calling Put, 
    * if there was no sequence number in the map, we use checkAndPut with value to check being the row `r`, and column such as `cf:cq_streams_seq_num` with no value, and at the same time as we put `(r,cf:cq,v)`, we also put `(r,cf:cq_streams_seq_num,0)`, and put 0 in the map as the sequence number for the row and that column family.
    * If there was a sequence number in the map, let's call it `i`.   Use use checkAndPut with the check being row `r`, the column `cf:streams_seq_num`, and the value `i`, and we put `(r,cf:cq_streams_seq_num,i+1)` into HBase along with the `(r,cf:cq,v)`, and increment `i` in our internal tables.  

On drain: do nothing.
On checkpoint: save the counters.
On reset: restore the counters.  

Instead of using `streams_seq_num` has the column qualifier, we could use the consistent region sequence number, and then the set of counters we'd have to save would correspond to only one consistent region.  However, this would mean we'd need something to clean up the column qualifiers for the retired consistent regions.  

###HBASEGet 
**Code** Not allowed as a source in a consistent region; no other code changes.  
**Documention**  See the potential problem when used in combination with HBASEPut.

###HBASEDelete
**Code** Not allowed as a source in a consistent region.  Disable if deleteAllVersions is false.  On drain, empty the buffer.   
**Documentation**  If deleteAllVersions is true, then two deletes have the same effect as a single later delete, but when deleteAllVersions is false, if there's a reset then you'd end up in a strange state in which you'd delete two versions of value instead of one--for this reason, we disallow deleteAllVersions in a consistent region.  On drain, HBASEDelete applies all outstanding deletes if it has any in the buffer.  No special action is taken on reset.  




