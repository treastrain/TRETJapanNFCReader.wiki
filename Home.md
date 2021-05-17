# Types

  - [NFCReaderSession](./NFCReaderSession):
    The abstract base class that represents a reader session for detecting NFC tags.
  - [NFCTagReaderSession](./NFCTagReaderSession):
    A reader session for detecting ISO7816, ISO15693, FeliCa, and MIFARE tags.
  - [FeliCaPollingRequestCode](./FeliCaPollingRequestCode):
    Request code parameter for the polling command.
  - [FeliCaPollingTimeSlot](./FeliCaPollingTimeSlot):
    Time slot parameter for the polling command.
  - [NDEFStatus](./NDEFStatus):
    Constants that indicate status for an NDEF tag.
  - [NDEFStatus.CaseError](./NDEFStatus_CaseError)
  - [NFCTag](./NFCTag):
    An object that represents an NFC tag object.
  - [NDEFPayload.TypeNameFormat](./NDEFPayload_TypeNameFormat):
    The Type Name Format values that specify the content type for the payload data in an NFC NDEF message.
  - [ReaderError.Code](./ReaderError_Code)
  - [FeliCaPollingResponse](./FeliCaPollingResponse):
    Response from Polling command.
  - [FeliCaRequestSpecificationVersionResponse](./FeliCaRequestSpecificationVersionResponse):
    Response from Request Specification Version command.
  - [FeliCaRequsetServiceV2Response](./FeliCaRequsetServiceV2Response):
    Response from Request Service V2 command.
  - [FeliCaStatusFlag](./FeliCaStatusFlag):
    Response status flags.
  - [FeliCaTag](./FeliCaTag):
    An interface for interacting with a FeliCa™ tag.
  - [ISO15693MultipleBlockSecurityStatus](./ISO15693MultipleBlockSecurityStatus):
    Response of Get Multiple Block Security Status command.
  - [ISO15693RequestFlag](./ISO15693RequestFlag)
  - [ISO15693ResponseFlag](./ISO15693ResponseFlag)
  - [ISO15693SystemInfo](./ISO15693SystemInfo):
    Response of Get System Info commnad.
  - [NDEFMessage](./NDEFMessage)
  - [NDEFPayload](./NDEFPayload)
  - [NDEFTag](./NDEFTag)
  - [NFCTagReaderSession.PollingOption](./NFCTagReaderSession_PollingOption):
    Options that determine the type of tags that a reader session should detect during a polling sequence.
  - [ReaderError](./ReaderError):
    Possible errors returned by NFCKit and CoreNFC framework reader session.

# Protocols

  - [NDEFTagProtocol](./NDEFTagProtocol)
  - [NFCReaderSessionProtocol](./NFCReaderSessionProtocol):
    A general interface for interacting with a reader session.
  - [NFCTagReaderSessionDelegate](./NFCTagReaderSessionDelegate):
    Tag reader session delegate.

# Global Typealiases

  - [FeliCaEncryptionId](./FeliCaEncryptionId):
    Encryption Identifier parameter in response of Request Service V2.

# Global Variables

  - [ErrorDomain](./ErrorDomain)
  - [ISO15693TagResponseErrorKey](./ISO15693TagResponseErrorKey):
    Key in NSError userInfo dictionary.  The corresponding value is the NSUInteger error code from tag's response. Refer to ISO15693 specification for the error code values.
  - [TagResponseUnexpectedLengthErrorKey](./TagResponseUnexpectedLengthErrorKey):
    Key in NSError userInfo dictionary.  Presence of this key indicates the received response packet length is invalid.

# Extensions

  - [FeliCaEncryptionId](./FeliCaEncryptionId)
