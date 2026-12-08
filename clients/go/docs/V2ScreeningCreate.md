# V2ScreeningCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **string** |  | 
**Candidate** | Pointer to [**V2Candidate**](V2Candidate.md) | The candidate, for a candidate profile (every profile unless it says organisation). | [optional] 
**ScreenedOrganisation** | Pointer to [**V2ScreenedOrganisation**](V2ScreenedOrganisation.md) | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional] 
**Checks** | Pointer to [**[]V2ScreeningCheck**](V2ScreeningCheck.md) |  | [optional] 
**ScreeningNotes** | Pointer to [**[]V2ScreeningNoteInput**](V2ScreeningNoteInput.md) |  | [optional] 
**HoldForScreener** | Pointer to **bool** | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners&#39; to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional] [default to false]
**DivisionId** | Pointer to **string** | Create the screening for this department instead of the token&#39;s own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional] 

## Methods

### NewV2ScreeningCreate

`func NewV2ScreeningCreate(profileId string, ) *V2ScreeningCreate`

NewV2ScreeningCreate instantiates a new V2ScreeningCreate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV2ScreeningCreateWithDefaults

`func NewV2ScreeningCreateWithDefaults() *V2ScreeningCreate`

NewV2ScreeningCreateWithDefaults instantiates a new V2ScreeningCreate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *V2ScreeningCreate) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *V2ScreeningCreate) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *V2ScreeningCreate) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### GetCandidate

`func (o *V2ScreeningCreate) GetCandidate() V2Candidate`

GetCandidate returns the Candidate field if non-nil, zero value otherwise.

### GetCandidateOk

`func (o *V2ScreeningCreate) GetCandidateOk() (*V2Candidate, bool)`

GetCandidateOk returns a tuple with the Candidate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCandidate

`func (o *V2ScreeningCreate) SetCandidate(v V2Candidate)`

SetCandidate sets Candidate field to given value.

### HasCandidate

`func (o *V2ScreeningCreate) HasCandidate() bool`

HasCandidate returns a boolean if a field has been set.

### GetScreenedOrganisation

`func (o *V2ScreeningCreate) GetScreenedOrganisation() V2ScreenedOrganisation`

GetScreenedOrganisation returns the ScreenedOrganisation field if non-nil, zero value otherwise.

### GetScreenedOrganisationOk

`func (o *V2ScreeningCreate) GetScreenedOrganisationOk() (*V2ScreenedOrganisation, bool)`

GetScreenedOrganisationOk returns a tuple with the ScreenedOrganisation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScreenedOrganisation

`func (o *V2ScreeningCreate) SetScreenedOrganisation(v V2ScreenedOrganisation)`

SetScreenedOrganisation sets ScreenedOrganisation field to given value.

### HasScreenedOrganisation

`func (o *V2ScreeningCreate) HasScreenedOrganisation() bool`

HasScreenedOrganisation returns a boolean if a field has been set.

### GetChecks

`func (o *V2ScreeningCreate) GetChecks() []V2ScreeningCheck`

GetChecks returns the Checks field if non-nil, zero value otherwise.

### GetChecksOk

`func (o *V2ScreeningCreate) GetChecksOk() (*[]V2ScreeningCheck, bool)`

GetChecksOk returns a tuple with the Checks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecks

`func (o *V2ScreeningCreate) SetChecks(v []V2ScreeningCheck)`

SetChecks sets Checks field to given value.

### HasChecks

`func (o *V2ScreeningCreate) HasChecks() bool`

HasChecks returns a boolean if a field has been set.

### GetScreeningNotes

`func (o *V2ScreeningCreate) GetScreeningNotes() []V2ScreeningNoteInput`

GetScreeningNotes returns the ScreeningNotes field if non-nil, zero value otherwise.

### GetScreeningNotesOk

`func (o *V2ScreeningCreate) GetScreeningNotesOk() (*[]V2ScreeningNoteInput, bool)`

GetScreeningNotesOk returns a tuple with the ScreeningNotes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScreeningNotes

`func (o *V2ScreeningCreate) SetScreeningNotes(v []V2ScreeningNoteInput)`

SetScreeningNotes sets ScreeningNotes field to given value.

### HasScreeningNotes

`func (o *V2ScreeningCreate) HasScreeningNotes() bool`

HasScreeningNotes returns a boolean if a field has been set.

### GetHoldForScreener

`func (o *V2ScreeningCreate) GetHoldForScreener() bool`

GetHoldForScreener returns the HoldForScreener field if non-nil, zero value otherwise.

### GetHoldForScreenerOk

`func (o *V2ScreeningCreate) GetHoldForScreenerOk() (*bool, bool)`

GetHoldForScreenerOk returns a tuple with the HoldForScreener field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHoldForScreener

`func (o *V2ScreeningCreate) SetHoldForScreener(v bool)`

SetHoldForScreener sets HoldForScreener field to given value.

### HasHoldForScreener

`func (o *V2ScreeningCreate) HasHoldForScreener() bool`

HasHoldForScreener returns a boolean if a field has been set.

### GetDivisionId

`func (o *V2ScreeningCreate) GetDivisionId() string`

GetDivisionId returns the DivisionId field if non-nil, zero value otherwise.

### GetDivisionIdOk

`func (o *V2ScreeningCreate) GetDivisionIdOk() (*string, bool)`

GetDivisionIdOk returns a tuple with the DivisionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDivisionId

`func (o *V2ScreeningCreate) SetDivisionId(v string)`

SetDivisionId sets DivisionId field to given value.

### HasDivisionId

`func (o *V2ScreeningCreate) HasDivisionId() bool`

HasDivisionId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


