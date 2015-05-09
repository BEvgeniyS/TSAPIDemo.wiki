Tested so far:

### Acs
* acsOpenStream - no known issues
* acsCloseStream - no known issues
* acsAbortStream - no known issues
* acsGetEventBlock - no known issues
* acsGetEventPoll - no known issues
* acsSetESR - no known issues. !need to make sure no TSAPI call happen during callback!
* acsEventNotify - no known issues
* acsEnumServerNames - need to try output when there are more than one serverIDs
* acsQueryAuthInfo - no known issues

### Csta
* cstaSnapshotDeviceReq - no known issues
* cstaSnapshotCallReq - no known issues
* cstaGetDeviceList - returns empty list (need more testing/AES configuring)
* cstaGetAPICaps - no known issues
* cstaClearCall - no known issues
* cstaClearConnection - no known issues
* cstaQueryCallMonitor - no known issues
* cstaAlternateCall - no known issues
* cstaConferenceCall - conference created when call1 is on hold and call2 is active
* cstaConsultantCall - no known issues
* cstaDeflectCall - no known issues
* cstaHoldCall - no known issues
* cstaMakeCall - no known issues
* cstaMakePredictiveCall - no known issues
* cstaPickupCall - no known issues
* cstaReconnectCall - no known issues. First call appearence should be on hold, second call appearence should be active
* cstaTransferCall - no known issues
* cstaSetAgentState - no known issues
* cstaQueryAgentState - no known issues
* cstaQueryDeviceInfo - no known issues
* cstaQueryDoNotDisturb - no known issues
* cstaQueryForwarding - no known issues
* cstaQueryMsgWaitingInd - no known issues
* attQueryTimeOfDay - no known issues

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
* attSelectiveListeningHold - works with first call appearence
* attSelectiveListeningRetrieve - works with first call appearence
* attSingleStepConferenceCall - no known issues
* attSingleStepTransferCall - no known issues
* attSetAdviceOfCharge - no known issues (not sure how to test)
* attV6SetAgentState, attSetAgentState - no known issues
* attSetBillRate - no known issues
* attQueryAcdSplit - no known issues
* attQueryAgentLogin - no known issues
* attQueryCallClassifier - no known issues
* attQueryDeviceName - returned ATT_QUERY_DEVICE_NAME_CONF differs from value in SDK
* attQueryEndpointRegistrationInfo - untested, need PDV11
* attMakeVersionString - no known issues
* attQueryUCID - no known issues
* attQueryStationStatus - no known issues
* attV10QueryStationStatus - untested, need PDV10
* attQueryTrunkGroup - no known issues
