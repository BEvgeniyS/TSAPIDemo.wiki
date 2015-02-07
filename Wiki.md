Tested so far:

* acsOpenStream - no known issues
* acsCloseStream - no known issues
* acsAbortStream - no known issues
* acsGetEventBlock - no known issues
* acsGetEventPoll - no known issues
* acsSetESR - outputs to Debug. !need to make sure no TSAPI call happen during callback!<br />  
* cstaSnapshotDeviceReq - no known issues
* cstaSnapshotCallReq - no known issues
* cstaGetDeviceList - returns empty list (need more testing/AES configuring)
* cstaClearCall - one-x agent experienced graphical glitches after call cleared (sometimes)<br />  
* attMakeVersionString - no known issues
* attQueryUCID - no known issues
* acsEventNotify - outputs to Debug. no known issues
* acsEnumServerNames - need to try output when there are more than one serverIDs.

