# V2ScreeningCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profile_id** | **UUID** |  | 
**candidate** | [**V2Candidate**](V2Candidate.md) | The candidate, for a candidate profile (every profile unless it says organisation). | [optional] 
**screened_organisation** | [**V2ScreenedOrganisation**](V2ScreenedOrganisation.md) | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional] 
**checks** | [**List[V2ScreeningCheck]**](V2ScreeningCheck.md) |  | [optional] 
**screening_notes** | [**List[V2ScreeningNoteInput]**](V2ScreeningNoteInput.md) |  | [optional] 
**hold_for_screener** | **bool** | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners&#39; to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional] [default to False]
**division_id** | **UUID** | Create the screening for this department instead of the token&#39;s own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional] 

## Example

```python
from pescheck.models.v2_screening_create import V2ScreeningCreate

# TODO update the JSON string below
json = "{}"
# create an instance of V2ScreeningCreate from a JSON string
v2_screening_create_instance = V2ScreeningCreate.from_json(json)
# print the JSON string representation of the object
print(V2ScreeningCreate.to_json())

# convert the object into a dict
v2_screening_create_dict = v2_screening_create_instance.to_dict()
# create an instance of V2ScreeningCreate from a dict
v2_screening_create_from_dict = V2ScreeningCreate.from_dict(v2_screening_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


