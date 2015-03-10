Tested so far:

### Acs
* acsOpenStream - no known issues
* acsCloseStream - no known issues
* acsAbortStream - no known issues
* acsGetEventBlock - no known issues
* acsGetEventPoll - no known issues
* acsSetESR - outputs to Debug. !need to make sure no TSAPI call happen during callback!. Callback on a garbage collected delegate may happen.
* acsEventNotify - outputs to Debug. no known issues
* acsEnumServerNames - need to try output when there are more than one serverIDs
* acsQueryAuthInfo - no known issues

### Csta
* cstaSnapshotDeviceReq - no known issues
* cstaSnapshotCallReq - no known issues
* cstaGetDeviceList - returns empty list (need more testing/AES configuring)
* cstaGetAPICaps - no known issues
* cstaClearCall - possible one-x agent inconsistencies
* cstaClearConnection - no known issues
* cstaQueryCallMonitor - no known issues
* cstaAlternateCall - possible one-x agent inconsistencies  
* cstaConferenceCall - conference created when call1 is on hold and call2 is active
* cstaConsultantCall - no known issues
* cstaDeflectCall - no known issues
* cstaHoldCall - no known issues
* cstaMakeCall - no known issues
* cstaMakePredictiveCall - no known issues
* cstaPickupCall - no known issues
* cstaReconnectCall - no known issues. First call appearence should be on hold, second call appearence should be active

### Att
* attClearConnection - no issues but I need to understand the role of u2u info here
* attV6ConsultationCall, attConsultationCall - no known issues
* attV6DirectAgentCall, attDirectAgentCall - no known issues
* attV6SupervisorAssistCall, attSupervisorAssistCall - no known issues
* attV6MakeCall, attMakeCall - no known issues
* attV6DirectAgentCall, attDirectAgentCall - no known issues
* attV6MakePredictiveCall, attMakePredictiveCall - no known issues
* attV6ReconnectCall, attReconnectCall - no known issues
* attSendDTMFToneExt, attSendDTMFTone - no known issues
* attSelectiveListeningHold - works with first call appearence. Needs more testing on real devices
* attSelectiveListeningRetrieve - works with first call appearence. Needs more testing on real devices
* attMakeVersionString - no known issues
* attQueryUCID - no known issues

