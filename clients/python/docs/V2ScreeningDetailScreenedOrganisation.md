# V2ScreeningDetailScreenedOrganisation

The screened organisation when subject_type is organisation; null for a candidate screening.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**registration_number** | **str** |  | [optional] 

## Example

```python
from pescheck.models.v2_screening_detail_screened_organisation import V2ScreeningDetailScreenedOrganisation

# TODO update the JSON string below
json = "{}"
# create an instance of V2ScreeningDetailScreenedOrganisation from a JSON string
v2_screening_detail_screened_organisation_instance = V2ScreeningDetailScreenedOrganisation.from_json(json)
# print the JSON string representation of the object
print(V2ScreeningDetailScreenedOrganisation.to_json())

# convert the object into a dict
v2_screening_detail_screened_organisation_dict = v2_screening_detail_screened_organisation_instance.to_dict()
# create an instance of V2ScreeningDetailScreenedOrganisation from a dict
v2_screening_detail_screened_organisation_from_dict = V2ScreeningDetailScreenedOrganisation.from_dict(v2_screening_detail_screened_organisation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


