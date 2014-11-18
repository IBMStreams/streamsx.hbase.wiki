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
**Code** In source mode, need to add permit support so it can handle drain and reset calls properly.  **Documentation** On reset, the scan starts from the key where it left off; the table may have changed in the between the checkpoint and the reset.  

###HBASEPut 
**Code** Ensure the drain empties the buffer.  
**Documentation** Since two identical Puts have the same effect as a single put at the later time, we allow HBASEPut to be in a consistent region.  On drain, any buffered Puts are applies.  No special action happens on reset.

Note that this can result in undesirable behavior, if the consistent region involves a Get-modify-Put.  For example, if the operator does a Get, then increments the value, and then does a Put to the same spot, if there is a reset, some row keys may be incremented twice.  

That sort of problem may be avoidable using checkAndPut and some additional logic. 
   
**Alternative** An alternative would be to internally convert every Put to a checkAndPut to a column qualifier using an update id including the region sequence number and something else.  This "something else" gets complicated--if it's a plain old sequence number, it's easy to store and manage, but then a non-deterministic tuple arrival after a reset would result in some Puts being applied twice, and some being applied never.  An alternative would be keep an table of counters in the operator for each row or row-column-entry, this could be quite large.
 
Also, it's hard to see how to support a user-specified checkAndPut in this mode.   

###HBASEGet 
**Code** No code changes.  
**Documention**  See the potential problem when used in combination with HBASEPut.

###HBASEDelete
**Code** Disable if deleteAllVersions is false.  On drain, empty the buffer.   
**Documentation**  If deleteAllVersions is true, then two deletes have the same effect as a single later delete, but when deleteAllVersions is false, if there's a reset then you'd end up in a strange state in which you'd delete two versions of value instead of one--for this reason, we disallow deleteAllVersions in a consistent region.  On drain, HBASEDelete applies all outstanding deletes if it has any in the buffer.  No special action is taken on reset.  




