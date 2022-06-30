# The ECSS-E-TM-10-25 Requirements Model

The DEH-ReqIf library is used to a ReqIF file based on a ECSS-E-TM-10-25 population. In ECSS-E-TM-10-25 requirement data is organized as follows:

An `EngineeringModel` contains 1 or more `Iteration`
An `Iteration` contains 0 or more `RequirementsSpecification`
A `RequirementsSpecification` references 1 `DomainOfExpertise`
A `RequirementsSpecification` contains 0 or more `RequirementsGroup`
A `RequirementsGroup` contains 0 or more `RequirementsGroup`
A `RequirementsSpecification` contains 0 or more `Requirement`
A `Requirement` references 0 or 1 `RequirementsGroup` to represent the group allocation
A `Requirement` references 0 or more `Category`
A `Requirement` references 1 `DomainOfExpertise`
A `Requirement` contains 0 or more `Definition`
A `Requirement` contains 0 or more `SimpleParameterValue`
A `SimpleParameterValue` references a `ParameterType`
A `SimpleParameterValue` references 0 or 1 `MeasurementScale`, In case the referenced `ParameterType` is a `QuantityKind` then a `MeasurementScale` must be referenced, otherwise a `MeasurementScale` may not be referenced

# ECSS-E-TM-10-25 to ReqIF algorithm

Both ECSS-E-TM-10-25 and ReqIF provide an elaborate typing system to type the attributes requirements (using the `ParameterType` class in ECSS-E-TM-10-25, using the `DatatypeDefinition` in ReqIF). When the requirements of a ECSS-E-TM-10-25 `EngineeringModel` are to be transformed into ReqIF, it does not make sense to use the complete set of reference data. Two scenario's can be distinguished:
  - Without ReqIF Template: No ReqIF template has been provided that states what the structure of the requirements document shall be. The ECSS-E-TM-10-25 data-set is in the lead, only the `ParameterType`s referenced by `SimpleParameterValue` of the `Requirement`s, `RequirementsGroup`s and `RequirementsSpecification` need to be taken into account.
  - With ReqIF Template: A ReqIF template is provided that contains `DatatypeDefinition`s, `SpecObjectType`s and `SpecificationType`s. This data needs to be mapped to ECSS-E-TM-10-25.

## Without ReqIF Template

No ReqIF template has been provided that states what the structure of the ReqIF document shall be. ECSS-E-TM-10-25 is in the lead, only the `ParameterType`s referenced by `SimpleParameterValue` of the `Requirement`s, `RequirementsGroup`s and `RequirementsSpecification` need to be taken into account. 

- Step 1: Create a `DatatypeDefinitionXHTML` that will be used to capture the requirements text stored in the contained `Definition` of the `Requirement`, the name of the `DatatypeDefinitionXHTML` shall be **Text**.
- Step 2: Create the required `DataTypeDefinition`s: The smallest common demonitator to map `ScalarParameterType`s to `DatatypeDefinition` is determined by iterating through the (selected) `RequirementsSpecification` and the contained `RequirementGroup`s and `Requirement`s and their `SimpleParameterValue` to find the used `ScalarParameterType`. For each identified `ScalarParameterType` a corresponding `DataTypeDefinition` is created.
- Step 3: Create a `DatatypeDefinitionString` to capture any category that may be referenced by a `Requirement` or `RequirementsSpecification`, the name of the `DatatypeDefinitionString` shall be **Categories**.
- Step 4: Create **one** `SpecificationType` based on the smallest common denominator of referenced `ParameterType`s of all the (selected) `RequirementsSpecification`s, including the category `DatatypeDefinitionString`.
- Step 5: Create **one** `SpecObjectType` based on the smallest common denominator of referenced `ParameterType`s of all the `Requirement`s, including the **text** `DatatypeDefinitionXHTML` defined in Step 1, as well as the category `DatatypeDefinitionString`.
- Step 6: Create for each `Requirement` a `SpecObject`, for each `SimpleParamterValue` contained by the `Requirement` create a corresponding `AttributeValue`. In case no `SimpleParamterValue` exists in the `Requirement` then create one with the default value set.
- Step 7: Create for each `RequirementsSpecification` a `Specification`, for each `SimpleParamterValue` contained by the `RequirementsSpecification` create a corresponding `AttributeValue`. In case no `SimpleParamterValue` exists in the `RequirementsSpecification` then create one with the default value set.
- Step 8: Add the `RequirementGroup`s and `Requiremnt`s as `SpecHierarchy` objects to the associated `RequirementsSpecification`.
- Step 8: write the ReqIF file.

## With ReqIF Template

A ReqIF template is provided that contains `DatatypeDefinition`s, `SpecObjectType`s and `SpecificationType`s. The ReqIF template is in the lead, the data needs to be mapped to ECSS-E-TM-10-25.

  - Step 1: Read the provided ReqIF template.
  - Step 2: Map the existing `AttributeDefinition`s to `ParameterType`s (this can be prepared in a mapping document that is also read or by means of the ECSS-E-TM-10-25 `ExternalIdentifierMap` and `IdCorrespondence`). In case not all `AttributeDefinition`s have been mapped a warning shall be issued, the ReqIF generation shall continue.
  - Step 3: Assert that only `SpecObjectType` exists, in case multiple exist issue a warning stating that the first one will be used and continue.
  - Step 4: Assert that only `SpecificationType` exists, in case multiple exist issue a warning stating that the first one will be used and continue.
  - Step 5: Create for each `Requirement` a `SpecObject`, for each `SimpleParameterValue` contained by the `Requirement` create a corresponding `AttributeValue`. In case no `SimpleParameterValue` exists in the `Requirement` then create one with the default value set.
  - Step 6: Create for each `RequirementsSpecification` a `Specification`, for each `SimpleParameterValue` contained by the `RequirementsSpecification` create a corresponding `AttributeValue`. In case no `SimpleParameterValue` exists in the `RequirementsSpecification` then create one with the default value set.
  - Step 7: Create for each `RequirementsGroup` a `SpecObject`, for each `SimpleParameterValue` contained by the `RequirementsGroup` create a corresponding `AttributeValue`. In case no `SimpleParameterValue` exists in the `RequirementsGroup` then create one with the default value set.
  - Step 8: Add the `RequirementGroup`s and `Requirement`s as `SpecHierarchy` objects to the associated `RequirementsSpecification`.
  - Step 9: write a new ReqIF file that contains the template specified `DataTypeDefinition`s and `SpecType`s, do **not** overwrite the template.

> NOTE: currently a ReqIF template that contains at most one `SpecObjectType` and at most one `SpecificationType` can be supported. In case more are present, only the first ones will be used and applied to all `Requirement`s and `RequirementsSpecification`s respectively.

# Mapping Rules

The following sections/tables provide an overview how each ECSS-E-TM-`0-25 type is mapped to a ReqIF type.
## Reference Data
| ECSS-E-TM-10-25 Annex A                | ReqIF                                | Comments                    |
|----------------------------------------|--------------------------------------|---------------------------- |
| __ScalarParameterType__                | __DatatypeDefinition__               | -                           |
| BooleanParameterType                   | DatatypeDefinitionBoolean            | -                           |
| DateParameterType                      | DatatypeDefinitionDate               | -                           |
| DateTimeParameterType                  | DatatypeDefinitionDate               | -                           |
| EnumerationParameterType               | DatatypeDefinitionEnumeration        | -                           |
| EnumerationValueDefinition             | EnumValue                            | -                           |
| __QuantityKind__                       | DatatypeDefinitionInteger            | -                           |
| __QuantityKind__                       | DatatypeDefinitionReal               | -                           |
|                                        | DatatypeDefinitionString             | all text is mapped to XHTML |
| TextParameterType                      | DatatypeDefinitionXHTML              | -                           |

## Requirements Data

| ECSS-E-TM-10-25 Annex A                | ReqIF               | Comments |
|----------------------------------------|---------------------|----------|
| EngineeringModel                       | ReqIF               | -        |
| RequirementsSpecification              | Specification       | -        |
| Requirement                            | SpecObject          | -        |
| RequirementsGroup                      | SpecObject          | -        |
| SimpleParameterValue                   | AttributeValue      | -        |